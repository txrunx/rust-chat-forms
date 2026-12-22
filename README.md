# Rust Chat Forms

Forms that ask one question at a time, like a chat, for quote requests, bookings and first questions. One small Rust program with a web dashboard, sign-in and alerts.

![A chat that asks for a quote](/docs/chats.jpg)

## What it does

- Asks one question at a time, like a chat. People answer on a phone or computer without signing in.
- Takes written answers, buttons, email addresses, phone numbers, numbers and dates, and asks again when something looks wrong.
- Skips questions that don't matter: each button can lead to its own step, or to the end.
- Uses earlier answers in later texts, like "Thanks, {Name}".
- Keeps every answer as soon as it is given, so you also see people who stopped halfway, and at which question.
- Sends each finished chat to Slack, Discord or any JSON webhook, and exports everything as a spreadsheet.
- Can be shown inside your own website.

It is inspired by Typebot and written from scratch.

Set `site` under `[server]` in `client.toml` to the public address, so the link you copy is the right one.

To show a chat inside a website, add that website to `websites` under `[server]`, start the program again, and paste the code from the chat's page. The website needs `https`, and so does this program.

## Know the limits

- It follows the steps you write. It has no AI and can't answer questions.
- One person can chat more than once.
- After the last question, answers can't be changed any more, because they were already sent on.
- Each answer loads the page again. That is quick, but there is no typing animation.
- It doesn't take files or payments, and it doesn't book times in a calendar.
- Unfinished chats are deleted after 30 days. A chat form holds up to 20,000 chats.
- You collect names and phone numbers, so tell people what you use them for. The usual privacy rules apply to you.

## Run it on Windows

You need [Rust](https://rustup.rs) and nothing else. The first build downloads the right toolchain and takes a few minutes.

```powershell
cargo run --release
```

Open <http://127.0.0.1:8080> and create the admin account.

## Run it on Linux

The Linux build has not been tested yet. It needs a C compiler, `pkg-config` and the OpenSSL headers.

```sh
RUSTUP_TOOLCHAIN=stable cargo run --release
```

## Set it up for a client

1. Copy this repository.
2. Edit `client.toml`: name, colours, time zone, and which apps are on.
3. Replace `branding/logo.svg`.
4. Start it and create the admin account **before** the site is reachable from the internet. Until then, the first visitor could create it.
5. Put it behind a web server that provides HTTPS, pass on the original `Host` header, and set `secure_cookies = true`.

Back up the `data` folder while the program is stopped. It holds everything.

## Test it

```powershell
cargo test
```

The tests start the real server on a free port and use it like a browser would.

## More apps

This project is made from [rust-client-starter](https://github.com/txrunx/rust-client-starter), which has all apps together in one dashboard.
