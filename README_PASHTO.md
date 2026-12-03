# د ټولنیزې شبکې Backend (FastAPI + SQLite)

دا د فیسبوک په څېر د سیستم لومړنی Backend دی. Frontend (HTML/CSS/JavaScript) به وروسته ورسره ونښلوو.

## اړتیاوې
- Python 3.10 یا پورته
- انټرنېټ یوازې د لومړي ځل لپاره د کتابتونونو د نصبولو لپاره

## نصب او چلول
په کمپیوټر یا Android کې د Termux له لارې:

```bash
python -m pip install -r requirements.txt
uvicorn app.main:app --host 0.0.0.0 --port 8000 --reload
```

بیا په براوزر کې دا ادرس خلاص کړه:

`http://127.0.0.1:8000/docs`

په Android کې که Termux کاروې، د هماغه موبایل براوزر کې هم پورته ادرس خلاصېږي.

## API لارې (Endpoints)

| طریقه | لاره | دنده |
|---|---|---|
| POST | `/auth/register` | نوی حساب جوړول |
| POST | `/auth/login` | ننوتل |
| GET | `/users/me` | د خپل حساب معلومات |
| GET | `/users/{user_id}` | د کارونکي معلومات |
| POST | `/posts` | پوسټ جوړول |
| GET | `/posts` | د پوسټونو Feed |
| DELETE | `/posts/{post_id}` | خپل پوسټ ړنګول |
| POST | `/posts/{post_id}/like` | لایک/Un-like |
| GET | `/posts/{post_id}/comments` | د پوسټ تبصرې |
| POST | `/posts/{post_id}/comments` | تبصره کول |
| DELETE | `/comments/{comment_id}` | خپله تبصره ړنګول |

## د API کارولو مهم ټکي
1. لومړی `/auth/register` یا `/auth/login` وکاروه.
2. ترلاسه شوی `access_token` د هرې خوندي لارې لپاره د `Authorize` له لارې ورکړه.
3. د پوسټ جوړولو بېلګه:
```json
{"content": "سلام نړۍ! دا زما لومړی پوسټ دی."}
```
4. د تبصرې بېلګه:
```json
{"content": "ډېر ښه پوسټ!"}
```

## د پروژې فایلونه
- `app/main.py` — د API ټولې لارې
- `app/models.py` — د SQLite جدولونه
- `app/schemas.py` — د معلوماتو اعتبارسنجونه
- `app/security.py` — د پاسورډ خوندي کول او Token
- `app/database.py` — د ډیټابېس اتصال
- `social.db` — په لومړي ځل د چلولو پر مهال په خپله جوړېږي

## د امنیت یادونه
دا د زده کړې او لومړني Prototype لپاره دی. د عامه/Production استعمال مخکې:
- `SECRET_KEY` د چاپېریال متغیر له لارې قوي او شخصي کړه.
- `allow_origins=["*"]` د خپل Frontend په دقیق ادرس محدود کړه.
- HTTPS، د عکسونو خوندي اپلوډ، د راپور/بلاک سیستم، Rate limiting او د پټنوم د بیا ترلاسه کولو بهیر ورزیات کړه.
