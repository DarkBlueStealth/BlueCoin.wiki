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
> Blah blah blah

* ## FoundHash
> Why why why

* ## CheckBalance
> Even more why

* ## Transaction
> Why more why

* ## DeleteAccount
> Help me ack

* ## VerifyUser
> More useless methods

* ## ChangePassword
> Another one reee

* ## AccountValid
> MORE? HELP ME