## Intro

### Abbreviations

- PAT: Personal Authentication Token

## Using Git Credential Manager

- Download the latest EXE from the Releases page https://github.com/microsoft/Git-Credential-Manager-Core/releases/, choosing the `gmcoreuser-win...exe` version ("user" being the version that can be installed and used without admin access)
Installed the downloaded EXE file normally (I don't remember if there are any options; if so, just choose whatever the default is)
- Using your usual Git client, perform any operation that requires GitHub authentication
- If everything is configured correctly, halfway through the Git command it should automatically open a window asking for either a PAT, or to continue with browser authentication. You can choose the latter, and a browser window or tab will be created to perform the authentication
- Follow the prompts, choosing the default options if needed
- Once that is done, the Git operation should proceed, and further similar Git commands should be performed directly without requiring authenticating again