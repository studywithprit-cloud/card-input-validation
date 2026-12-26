# Card Format Lab

An offline input-format exercise. Open index.html and use fictional test data only. It checks sample issuer prefixes, the Luhn checksum, month and year, and security-code length. A pass says nothing about account existence, funds or fraud.

The preview masks the number and security code. Successful submission clears the code. The app makes no external requests and saves no check history. Earlier versions may have left checkHistory in site storage. Clear that key in your browser if you want to remove old entries.

## Check the demo

Use a fictional name, a payment provider test number, a future MM/YY and a dummy code. Change the last digit to exercise the checksum error. Try an invalid month. Inspect the network and storage panels to confirm no submissions leave the page.

## Local checks

Clear test data resets the preview and all inputs. Leaving the page also clears them. The page blocks network requests and form submission with a content security policy. Only use fictional examples.
