## Генерация продуктовых гипотез

### Проверка гипотез.

1. Среди пользователей есть те, кто каждый раз заводит новый аккаунт, чтобы пользовать триал-периодом.

Метод проверки: Для определения была произведена группировка по device_identifier. Было важно количество аккаунтов (различных user_id) на одних и тех же device_identifier.  

Результат: были определены топ 5 device_identifier по количеству аккаунтов:  
AP3A.240905.015.A2:  104880;  
TP1A.220624.014: 79695;  
UP1A.231005.007: 78066;  
BP2A.250605.031.A3: 73312;  
SP1A.210812.016: 34463.  
Всего device_identifier с количеством различных user_id>1: 8888.  

Вывод: анализ показал, что device_identifier не содержит ID устройства в некоторых случаях, поэтому для подтверждения гипотезы необходимо использовать поле appmetrica_device_id.  

Код, используемый для проверки гипотезы:  

```python
import pandas as pd

df = pd.read_csv(
    'devices.csv', sep=';', header=None, dtype=str, keep_default_na=False, encoding='utf-8-sig'
)

df[2] = df[2].str.strip()
df[1] = df[1].str.strip()

d = df[(df[2] != '') & (df[1] != '')]

counts = d.groupby(2)[1].nunique()
multi  = counts[counts > 1].sort_values(ascending=False)

print(len(multi)) #Количество device_identifier с количеством различных user_id>1  
print(multi.head(5)) #5 device_identifier с максимальным числом различных user_id 
```  

2. Как долго люди пользуются бесплатным тарифом, прежде чем купить тариф. Сколько клиентов покупает тариф без использования триала.  

Метод проверки:  
Использовались данные из двух таблиц: users и orders. В orders отсекались строки с status=paid. Проводилась группировка по user_id. Для каждого пользователя определялась дата первой покупки триала (orders.created_at) и дата регистрации (users.created_at), чтобы найти их разность и определить, как долго люди пользуются бесплатным тарифом, прежде чем купить тариф.  

Результат: 
Для 14870 пользователей, которые совершали покупку тарифа хотя бы 1 раз, мы выяснили, что в среднем 27 дней люди пользуются бесплатным тарифом, прежде чем купить тариф. 75% пользователей покупают тариф в первые 21 день после регистрации, при этом 50% - в первые 3 дня после регистрации. 542 пользователя покупает тариф в день регистрации - около 3%.  

Код, используемый для проверки гипотезы:

```python
import pandas as pd

users = pd.read_csv("users.csv", sep=";", header=None, encoding="utf-8-sig", low_memory=False)
orders = pd.read_csv("orders.csv", sep=";", header=None, encoding="utf-8-sig", low_memory=False, dtype={3: "string"})

users = users.rename(columns={0: "user_id", 5: "created_at", 9: "trial_used_at"})
orders = orders.rename(columns={1: "user_id", 3: "amount",4: "status", 5: "created_at", 8: "trial"})

users["user_id"] = pd.to_numeric(users["user_id"], errors="coerce").astype("Int64")
users["created_at"] = pd.to_datetime(users["created_at"], errors="coerce")

orders["user_id"] = pd.to_numeric(orders["user_id"], errors="coerce").astype("Int64")
orders["created_at"] = pd.to_datetime(orders["created_at"], errors="coerce")
orders["amount_num"] = pd.to_numeric(orders["amount"].str.replace('"', ''), errors="coerce")

paid = orders[(orders["status"] == "paid") & (orders["trial"] == "f") & (orders["amount_num"] > 0)].copy()

first_paid = (paid.groupby("user_id", as_index=False)["created_at"].min().rename(columns={"created_at": "first_paid_at"}))

result = users[["user_id", "created_at", "trial_used_at"]].merge(first_paid, on="user_id", how="left")
result["days_to_purchase"] = (result["first_paid_at"] - result["created_at"]).dt.days

zero_day_buyers = result[(result["days_to_purchase"] >= 0) & (result["days_to_purchase"] < 1)]

result = result[(result["days_to_purchase"] >= 0)]

print(len(zero_day_buyers)) #количество пользователей которые приобрели триал в день регистрации

print(result["days_to_purchase"].describe()) #сведения для определения того, как долго люди используют бесплатный тариф прежде чем купить тариф.
```

3. Определение типовых ошибок на основе логов.

Метод проверки:
Мы провели анализ на основе логов 60 пользователей и подсчитали количество ошибок каждого типа. 

Результат:
Всего файлов: 8153.
Количество ошибок: [E]: 191611, [F]: 1393, всего: 193004. 

Топ 20 ошибок:
| № | Тип ошибки | Кол-во | Доля от всех ошибок |
|---|---|---|---|
| 1 | network_exception | 117981 | 61,1% |
| 2 | websocket_connect_failed | 37038 | 19,2% |
| 3 | 401_unauthorized | 27268 | 14,1% |
| 4 | connect failed: TimeoutException (5s) | 2858 | 1,5% |
| 5 | keychain_-25308 | 2010 | 1,0% |
| 6 | Handshake failed: TimeoutException (5s) | 1428 | 0,7% |
| 7 | [VpnBlocObserver] Failed to schedule notification: PlatformException | 974 | 0,5% |
| 8 | Exception occurred while starting the VPN: Exception: vpn_worker exited with code... | 332 | 0,2% |
| 9 | Exception occurred while starting the VPN: TimeoutException: Vpn did not turn on... | 240 | 0,1% |
| 10 | RemoteConfig fetch failed. Error: TimeoutException (2s) | 229 | 0,1% |
| 11 | RetryInterceptor: Retry failed at attempt 1 for api/v1/auth/verify | 201 | 0,1% |
| 12 | Token refresh failed | 159 | 0,08% |
| 13 | Failed to refresh tokens | 149 | 0,08% |
| 14 | RetryInterceptor: Retry failed at attempt 1 for api/v3/app/info | 142 | 0,07% |
| 15 | Error creating cloud messaging service: [firebase_messaging/unknown] Notifications... | 122 | 0,06% |

Вывод: Таким образом, на каждый log-файл в среднем приходится примерно 23 ошибки. Особо высокая доля (94,4%) приходится на ошибки network_exception, websocket_connect_failed и 401_unauthorized. 572 ошибки были связаны с падением vpn-воркера или его слишком долгим запуском. Ошибки преимущественно фоновые - действия пользователя к ним не приводят.  

Код, используемый для проверки гипотезы:

```python
import re, zipfile
from pathlib import Path
from collections import Counter
import pandas as pd

LEVEL_RE = re.compile(r"\s\[([EF])\]\s+(.*)")

def error_signature(msg: str) -> str:
    m = msg.lower()
    if "401" in msg: return "401_unauthorized"
    if "ERROR_LIMIT_DEVICE" in msg: return "ERROR_LIMIT_DEVICE"
    if "-25308" in msg: return "keychain_-25308"
    if "apns-token-not-set" in msg: return "apns_token_not_set"
    if "no token found" in m: return "no_token_found"
    if "websocket" in m and ("connect failed" in m or "channel" in m): return "websocket_connect_failed"
    if "network exception" in m or "dioexception" in m: return "network_exception"
    if "stream done" in m or "closecode" in m: return "websocket_closed"
    return msg[:80].strip().rstrip(":.") or "unknown"

def parse_log_file(path: Path):
    errors = Counter()
    n_E = n_F = 0

    with open(path, encoding="utf-8", errors="ignore") as f:
        for line in f:
            m = LEVEL_RE.search(line)
            if m:
                level, msg = m.group(1), m.group(2).strip()
                if level == "E": n_E += 1
                else:            n_F += 1
                errors[error_signature(msg)] += 1

    return {
        "n_E": n_E,
        "n_F": n_F,
        "error_counts": dict(errors),
    }

def ensure_unzipped(zip_path: Path) -> Path:
    target = zip_path.with_suffix("")
    if target.exists() and any(target.glob("*.log")):
        return target
    target.mkdir(parents=True, exist_ok=True)
    with zipfile.ZipFile(zip_path) as z:
        z.extractall(target)
    return target

def scan_users(root: Path):
    file_rows, error_rows = [], []

    user_dirs = sorted([d for d in root.iterdir() if d.is_dir()])
    print(f"Найдено папок user_id: {len(user_dirs)}")

    for user_dir in user_dirs:
        user_id = user_dir.name

        zip_files  = sorted(user_dir.glob("*.zip"))
        unzip_dirs = sorted([d for d in user_dir.iterdir() if d.is_dir()])

        targets = []
        for z in zip_files:
            try:
                targets.append((z.stem, ensure_unzipped(z)))
            except Exception as e:
                print(f"{z}: {e}")
        for d in unzip_dirs:
            if any(d.glob("*.log")):
                targets.append((d.name, d))

        for source_id, source_dir in targets:
            log_files = sorted(source_dir.glob("*.log"))
            if not log_files:
                continue

            for log_file in log_files:
                info = parse_log_file(log_file)

                file_rows.append({
                    "user_id":   user_id,
                    "source_id": source_id,
                    "log_file":  log_file.name,
                    "n_E": info["n_E"],
                    "n_F": info["n_F"],
                })
                for sig, cnt in info["error_counts"].items():
                    error_rows.append({
                        "user_id":    user_id,
                        "source_id":  source_id,
                        "log_file":   log_file.name,
                        "error_type": sig,
                        "count":      cnt,
                    })

    return pd.DataFrame(file_rows), pd.DataFrame(error_rows)

ROOT = Path(__file__).resolve().parent / "logs"

files_df, errors_df = scan_users(ROOT)

if files_df.empty:
    print("Ничего не найдено.")
else:
    print(f"Файлов: {len(files_df)} | пользователей: {files_df.user_id.nunique()}")
    print(f"Всего [E]: {files_df.n_E.sum()} | [F]: {files_df.n_F.sum()}")
    print("\nТоп ошибок:")
    print(errors_df.groupby("error_type")["count"].sum().sort_values(ascending=False).head(15))
```
