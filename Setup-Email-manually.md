.. all deprecated, google doesn't allow "less secure apps" anymore. We need oauth2 or something

# Prequisites (covered in requirement setup)

```sh
pip3 install yagmail keyring keyrings.cryptfile
```

# Setup Email Credentials

```py
import keyring
keyring.set_password("yagmail", "...@gmail.com" "supersecretpassword")
```

# Test

```py

```


Sources:

- keyring: https://pypi.org/project/keyring/ (scroll for backends)