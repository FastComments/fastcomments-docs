- Python >= 3.8

Osnovna instalacija koristi isključivo standardnu biblioteku (pure-stdlib) i pruža SSO uslužne programe. Generirani
API klijent (`DefaultApi`/`PublicApi`/`ModerationApi`) zahtijeva `client` dodatak (extra), koji povlači
`urllib3 >= 1.25.3`, `python-dateutil >= 2.8.2`,
`pydantic >= 2.0.0` i `typing-extensions >= 4.0.0`:

```bash
pip install "fastcomments[client] @ git+https://github.com/fastcomments/fastcomments-python.git@v4.0.0"
```