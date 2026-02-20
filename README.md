# baseffrimport json
import time
import requests
from web3 import Web3

# ---------------- CONFIG ----------------

WS_RPC_URL = "wss://base-mainnet.g.alchemy.com/v2/YOUR_KEY"
CHAIN_ID = 8453

UNISWAP_V3_FACTORY = Web3.to_checksum_address(
    "0x1F98431c8aD98523631AE4a59f267346ea31F984"
)

# keccak256("Swap(address,address,int256,int256,uint160,uint128,int24)")
SWAP_TOPIC = "0xc42079f94a6350d7e6235f29174924f928cc2ac818eb64fed8004e115fbcca67"

# Example: WETH / USDC
TOKEN_A = Web3.to_checksum_address(
    "0x4200000000000000000000000000000000000006"
)
TOKEN_B = Web3.to_checksum_address(
    "0x833589fCD6eDb6E08f4c7C32D4f71b54bdA02913"
)
FEE = 500

MIN_USD_VALUE = 50_000

# Telegram
TELEGRAM_BOT_TOKEN = "YOUR_TELEGRAM_BOT_TOKEN"
TELEGRAM_CHAT_ID = "YOUR_CHAT_ID"

# ----------------------------------------


FACTORY_ABI_MIN = [
    {
        "name": "getPool",
        "type": "function",
        "stateMutability": "view",
        "inputs": [
            {"name": "tokenA", "type": "address"},
            {"name": "tokenB", "type": "address"},
            {"name": "fee", "type": "uint24"},
        ],
        "outputs": [{"name": "pool", "type": "address"}],
    }
]

POOL_ABI_MIN = [
    {
        "name": "token0",
        "type": "function",
        "stateMutability": "view",
        "inputs": [],
        "outputs": [{"name": "", "type": "address"}],
    },
    {
        "name": "token1",
        "type": "function",
        "stateMutability": "view",
        "inputs": [],
        "outputs": [{"name": "", "type": "address"}],
    },
]

ERC20_ABI_MIN = [
    {
        "name": "symbol",
        "type": "function",
        "stateMutability": "view",
        "inputs": [],
        "outputs": [{"name": "", "type": "string"}],
    },
    {
        "name": "decimals",
        "type": "function",
        "stateMutability": "view",
        "inputs": [],
        "outputs": [{"name": "", "type": "uint8"}],
    },
]


def to_int256(b: bytes) -> int:
    v = int.from_bytes(b, "big", signed=False)
    if v >= 2**255:
        v -= 2**256
    return v


def send_telegram(msg: str):
    url = f"https://api.telegram.org/bot{TELEGRAM_BOT_TOKEN}/sendMessage"
    requests.post(url, json={"chat_id": TELEGRAM_CHAT_ID, "text": msg})


def safe_call(fn, fallback):
    try:
        return fn()
    except Exception:
        return fallback


def connect():
    w3 = Web3(Web3.WebsocketProvider(WS_RPC_URL))
    if not w3.is_connected():
        raise RuntimeError("WebSocket connection failed")
    return w3


def main():
    while True:
        try:
            w3 = connect()
            print("Connected via WebSocket")

            factory = w3.eth.contract(
                address=UNISWAP_V3_FACTORY, abi=FACTORY_ABI_MIN
            )

            pool_addr = factory.functions.getPool(
                TOKEN_A, TOKEN_B, FEE
            ).call()

            if pool_addr == "0x0000000000000000000000000000000000000000":
                raise RuntimeError("Pool not found")

            pool_addr = Web3.to_checksum_address(pool_addr)
            print("Pool:", pool_addr)

            pool = w3.eth.contract(address=pool_addr, abi=POOL_ABI_MIN)

            token0_addr = pool.functions.token0().call()
            token1_addr = pool.functions.token1().call()

            token0 = w3.eth.contract(address=token0_addr, abi=ERC20_ABI_MIN)
            token1 = w3.eth.contract(address=token1_addr, abi=ERC20_ABI_MIN)

            sym0 = safe_call(lambda: token0.functions.symbol().call(), "token0")
            sym1 = safe_call(lambda: token1.functions.symbol().call(), "token1")
            dec0 = safe_call(lambda: token0.functions.decimals().call(), 18)
            dec1 = safe_call(lambda: token1.functions.decimals().call(), 18)

            print(f"Watching {sym0}/{sym1} swaps > {MIN_USD_VALUE}")

            subscription = w3.eth.filter(
                {
                    "address": pool_addr,
                    "topics": [SWAP_TOPIC],
                }
            )

            while True:
                for log in subscription.get_new_entries():
                    raw = bytes.fromhex(log["data"][2:])

                    amount0_raw = to_int256(raw[0:32])
                    amount1_raw = to_int256(raw[32:64])

                    amount0 = amount0_raw / (10 ** dec0)
                    amount1 = amount1_raw / (10 ** dec1)

                    usd_value = abs(amount1)

                    if usd_value < MIN_USD_VALUE:
                        continue

                    price = ""
                    if amount0 != 0:
                        price = abs(amount1) / abs(amount0)

                    tx = log["transactionHash"].hex()

                    message = (
                        f"🚨 BIG SWAP\n"
                        f"{sym0}: {amount0}\n"
                        f"{sym1}: {amount1}\n"
                        f"Value: {usd_value} {sym1}\n"
                        f"Price: {price} {sym1}/{sym0}\n"
                        f"Tx: {tx}"
                    )

                    print(message)
                    send_telegram(message)

                time.sleep(1)

        except Exception as e:
            print("Connection error:", str(e))
            print("Reconnecting in 5 seconds...")
            time.sleep(5)


if __name__ == "__main__":
    main()
