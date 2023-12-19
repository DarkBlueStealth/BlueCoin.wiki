# v1 API

This was the original API that was used for the **BlueCoin** system.

You can use this via POST requests and JSON, for instance if you wanted to signup you would need to do something like this:
```bash
curl --request POST \
  --url https://darkbluestealth.pythonanywhere.com/ \
  --header 'Content-Type: application/json' \
  --header 'User-Agent: Roblox/Linux' \
  --data '{"Method":"Signup", "Username":"wikitest", "Password":"PasswordHere"}'
```

* ## Signup
> Creates an account on the **BlueCoin** database, which begins with 0 bluecoins.

To create an account, use the following cURL command:

```bash
curl --request POST \
  --url https://darkbluestealth.pythonanywhere.com/ \
  --header 'Content-Type: application/json' \
  --header 'User-Agent: Roblox/Linux' \
  --data '{"Method":"Signup", "Username":"wikitest", "Password":"PasswordHere"}'
```

Replace wikitest with your username and PasswordHere with your desired password (dont use your actual password for websites!!)

* ## CheckHash
> Returns the payload of which to mine on.
```bash
curl --request POST \
  --url https://darkbluestealth.pythonanywhere.com/ \
  --header 'Content-Type: application/json' \
  --header 'User-Agent: Roblox/Linux' \
  --data '{"Method":"CheckHash", "Hash":"String"}'
```

* ## FoundHash
> Verifies if you have the correct nonce.
```bash
curl --request POST \
  --url https://darkbluestealth.pythonanywhere.com/ \
  --header 'Content-Type: application/json' \
  --header 'User-Agent: Roblox/Linux' \
  --data '{"Method":"FoundHash", "Username":"wikitest", "Hash":"String", "Nonce":"StringOrNumber","Outcome":"String"}'
```

* ## CheckBalance
> Returns the amount of coins the player owns (No, not Morsels.)
```bash
curl --request POST \
  --url https://darkbluestealth.pythonanywhere.com/ \
  --header 'Content-Type: application/json' \
  --header 'User-Agent: Roblox/Linux' \
  --data '{"Method":"CheckBalance", "Username":"wikitest", "Password":"PasswordHere"}'
```

* ## Transaction
> Sends BlueCoin to the recipent.
```bash
curl --request POST \
  --url https://darkbluestealth.pythonanywhere.com/ \
  --header 'Content-Type: application/json' \
  --header 'User-Agent: Roblox/Linux' \
  --data '{"Method":"Transaction", "Username":"wikitest", "Password":"PasswordHere", "ReceivingUser":"wikitest2", "Coins":"0.00001"}'
```

* ## DeleteAccount
> Deletes the account.
```bash
curl --request POST \
  --url https://darkbluestealth.pythonanywhere.com/ \
  --header 'Content-Type: application/json' \
  --header 'User-Agent: Roblox/Linux' \
  --data '{"Method":"DeleteAccount", "Username":"wikitest", "Password":"PasswordHere"}'
```

* ## VerifyUser
> Verifies if user has correct password
```bash
curl --request POST \
  --url https://darkbluestealth.pythonanywhere.com/ \
  --header 'Content-Type: application/json' \
  --header 'User-Agent: Roblox/Linux' \
  --data '{"Method":"VerifyUser", "Username":"wikitest", "Password":"PasswordHere"}'
```

* ## ChangePassword
> Changes the password of a user.
```bash
curl --request POST \
  --url https://darkbluestealth.pythonanywhere.com/ \
  --header 'Content-Type: application/json' \
  --header 'User-Agent: Roblox/Linux' \
  --data '{"Method":"ChangePassword", "Username":"wikitest", "Password":"PasswordHere", "NewPassword":"NewPasswordHere"}'
```

* ## AccountValid
> Checks if the requested username exists.
```bash
curl --request POST \
  --url https://darkbluestealth.pythonanywhere.com/ \
  --header 'Content-Type: application/json' \
  --header 'User-Agent: Roblox/Linux' \
  --data '{"Method":"AccountValid", "Username":"wikitest"}'
```