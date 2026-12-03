- Python >= 3.8

Η βασική εγκατάσταση είναι καθαρά stdlib και παρέχει τα εργαλεία SSO. Ο παραγόμενος
API client (`DefaultApi`/`PublicApi`/`ModerationApi`) χρειάζεται το extra `client`,
το οποίο συμπεριλαμβάνει τα `urllib3 >= 1.25.3`, `python-dateutil >= 2.8.2`,
`pydantic >= 2.0.0` και `typing-extensions >= 4.0.0`:

```bash
pip install "fastcomments[client] @ git+https://github.com/fastcomments/fastcomments-python.git@v4.0.0"
```