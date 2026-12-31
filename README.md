# mail

`mail.parse` reads a saved message in the application. It handles multipart messages, encoded headers, quoted-printable content and base64 attachments. It uses the [crypto package](https://github.com/hilen/crypto) for decoding.

Run `make test` to check the decoded subject, text and attachment bytes.
