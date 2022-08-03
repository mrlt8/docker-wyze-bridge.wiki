Two-factor authentication ("Two-Step Verification" in the wyze app) is supported and will automatically be detected, however additional steps are required to enter your verification code.

# Docker

- Echo the verification code directly to `/tokens/mfa_token.txt` by opening a second terminal window and using:

  ```bash
  docker exec -it wyze-bridge sh -c 'echo "123456" > /tokens/mfa_token.txt'
  ```

- Mount `/tokens/` locally and add your verification code to a file named `mfa_token.txt`:

  ```YAML
  volumes:
      - ./tokens:/tokens/
  ```

- Generate Time-based One-Time Passwords:

  You can have the bridge auto generate and enter a Time-based One-Time Password (TOTP) by adding the secret key to the file `/tokens/totp` on standard installs or `/config/wyze-bridge/totp` for Home Assistant installs. You will need to create the file if it doesn't exist and mount it if necessary.

# Home Assistant

Add your code to the text file: `/config/wyze-bridge/mfa_token.txt`.

# Portainer
  
Use the console to echo your code to the container:

  ```bash
  echo "123456" > /tokens/mfa_token.txt
  ```