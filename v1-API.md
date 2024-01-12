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
Codes (returned as content, not status code):
* 410: Missing parameters
* 200: Success
* 400: Username taken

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
Codes:
* 405: Has the correct hash.
* Any other string: New hash.

* ## FoundHash
> Verifies if you have the correct nonce.
```bash
curl --request POST \
  --url https://darkbluestealth.pythonanywhere.com/ \
  --header 'Content-Type: application/json' \
  --header 'User-Agent: Roblox/Linux' \
  --data '{"Method":"FoundHash", "Username":"wikitest", "Hash":"String", "Nonce":"StringOrNumber","Outcome":"String"}'
```
Codes:
* 100: Success.
* 403: User was invalid. or there wasnt enough zeroes.
* 402: Wrong hash.

As of 1/12/2024, you need 5 zeroes at the start of the hash.
(NOTICE): Waste Of Space miners only need 3 zeroes at the start of the hash.

* ## CheckBalance
> Returns the amount of coins the player owns (No, not Morsels.)
```bash
curl --request POST \
  --url https://darkbluestealth.pythonanywhere.com/ \
  --header 'Content-Type: application/json' \
  --header 'User-Agent: Roblox/Linux' \
  --data '{"Method":"CheckBalance", "Username":"wikitest", "Password":"PasswordHere"}'
```
Codes:
* E407: Invalid username.
* E406: Incorrect password.

* ## Transaction
> Sends BlueCoin to the recipent.
```bash
curl --request POST \
  --url https://darkbluestealth.pythonanywhere.com/ \
  --header 'Content-Type: application/json' \
  --header 'User-Agent: Roblox/Linux' \
  --data '{"Method":"Transaction", "Username":"wikitest", "Password":"PasswordHere", "ReceivingUser":"wikitest2", "Coins":"0.00001"}'
```
Codes:
* 410: Missing parameters
* 402: Amount was under 0.000001 BlueCoin.
* 401: Insufficent funds.
* 407: Receiving user does not exist.
* 400: Paying user does not exist.
* 200: Success

* ## DeleteAccount
> Deletes the account.
```bash
curl --request POST \
  --url https://darkbluestealth.pythonanywhere.com/ \
  --header 'Content-Type: application/json' \
  --header 'User-Agent: Roblox/Linux' \
  --data '{"Method":"DeleteAccount", "Username":"wikitest", "Password":"PasswordHere"}'
```
Codes:
* 100: Success.
* 412 Incorrect password.
* 411 Invalid user.

* ## VerifyUser
> Verifies if user has correct password
```bash
curl --request POST \
  --url https://darkbluestealth.pythonanywhere.com/ \
  --header 'Content-Type: application/json' \
  --header 'User-Agent: Roblox/Linux' \
  --data '{"Method":"VerifyUser", "Username":"wikitest", "Password":"PasswordHere"}'
```
Codes:
* True: Correct password.
* False: Incorrect password or invalid user.


* ## ChangePassword
> Changes the password of a user.
```bash
curl --request POST \
  --url https://darkbluestealth.pythonanywhere.com/ \
  --header 'Content-Type: application/json' \
  --header 'User-Agent: Roblox/Linux' \
  --data '{"Method":"ChangePassword", "Username":"wikitest", "Password":"PasswordHere", "NewPassword":"NewPasswordHere"}'
```
Codes:
* 100: Success.
* 408: Incorrect password.
* 407: Invalid user.

* ## AccountValid
> Checks if the requested username exists.
```bash
curl --request POST \
  --url https://darkbluestealth.pythonanywhere.com/ \
  --header 'Content-Type: application/json' \
  --header 'User-Agent: Roblox/Linux' \
  --data '{"Method":"AccountValid", "Username":"wikitest"}'
```
Codes:
* True: Real user.
* False: Fake user.
