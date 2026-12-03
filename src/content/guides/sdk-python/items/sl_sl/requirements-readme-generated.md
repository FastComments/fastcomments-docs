- Python >= 3.8

Osnovna namestitev je čisto stdlib in zagotavlja SSO pripomočke. Ustvarjeni
API odjemalec (`DefaultApi`/`PublicApi`/`ModerationApi`) potrebuje `client` extra,
ki vključuje `urllib3 >= 1.25.3`, `python-dateutil >= 2.8.2`,
`pydantic >= 2.0.0` in `typing-extensions >= 4.0.0`:

```bash
pip install "fastcomments[client] @ git+https://github.com/fastcomments/fastcomments-python.git@v4.0.0"
```