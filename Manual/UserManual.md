# User Manual

https://github.com/user-attachments/assets/11951698-762a-4771-b4c7-c669788bdc25

## Starting a new operate

Use "Menu Bar → Operate → Start" or "Toolbar → Start" to open the operate settings dialog.
Once you've completed your settings, you can open the operate.

- Using the menu bar

  <img width="1366" height="768" alt="start-menu-empty" src="https://github.com/user-attachments/assets/2fbcf7c6-9e51-4833-8808-a99348a0486e" />

- Using the toolbar

  <img width="1366" height="768" alt="start-toolbar-empty" src="https://github.com/user-attachments/assets/a7afd861-07f7-4cf0-9c17-41d17ae5ef17" />


- Setting an operate dialog

  <img width="1366" height="768" alt="start-setting" src="https://github.com/user-attachments/assets/9850c97c-8669-4f2b-a305-7a30b06c56a8" />

## Opening recent operate

You can open previously opened operate using "Menu Bar → Operate → Recent," "Toolbar → Recent," 
or the "Recent List" on the dock bar. Use saved settings to quickly open operate.

- Using the menu bar

  <img width="1366" height="768" alt="recent-menu" src="https://github.com/user-attachments/assets/7325e2d8-7937-4e55-bb45-da03168587cf" />

- Using the boolbar

  <img width="1366" height="768" alt="recent-toolbar" src="https://github.com/user-attachments/assets/3ef2fdfc-30ba-472d-b2f8-0e68aa563de2" />

- Using the dock

  <img width="1366" height="768" alt="recent-dock" src="https://github.com/user-attachments/assets/772cf691-11a1-4b90-b796-ad253b3df955" />

## Current operate's "Menu"

When an operate is started, a "Menu" for the current operate is inserted in the "Menu Bar → Operate" and "Toolbar."

This "Menu" allows you to control the current operate.
When switching between operations, this menu automatically switches to the current operation's menu.

- Menu bar
  - FreeRDP

    <img width="1366" height="768" alt="operate-freerdp-menu" src="https://github.com/user-attachments/assets/49f69078-394e-4a74-b87a-5dfc9253b4cb" />

  - SSH

    <img width="1366" height="768" alt="operate-ssh-menu" src="https://github.com/user-attachments/assets/62a4b7f4-580c-4d61-bbcf-a3b1ca82d222" />

- Toolbar
  - FreeRDP

    <img width="1366" height="768" alt="operate-freerdp-toolbar" src="https://github.com/user-attachments/assets/b243e312-78c1-4588-9e7c-67ac0da60418" />

  - SSH

    <img width="1366" height="768" alt="operate-ssh-toolbar" src="https://github.com/user-attachments/assets/86d107c7-bbc8-4047-98fb-311b11bd884f" />

## Active operation list

When an operation is started, the current operation is inserted
in "Menu Bar → View → Activity", "Toolbar → Activity", and the docked "Activity list".
You can use this to easily switch to the desired operation.

- Menu bar

  <img width="1366" height="768" alt="active-menu" src="https://github.com/user-attachments/assets/1eee48ae-3976-4a03-ac32-d2fdb8aed1e0" />


- Tool bar

  <img width="1366" height="768" alt="active-toolbar" src="https://github.com/user-attachments/assets/5ff3b332-3b17-4b1e-b68a-ded90e6b65f4" />

- Using the Dock

  <img width="1366" height="768" alt="active-dock" src="https://github.com/user-attachments/assets/98a76e14-9f3b-4e3c-b0c3-57ba5af5a123" />

## Sharing "Operation Parameters"

- The purpose of sharing "operation parameters" is:
  - Team collaboration. The team can access the same target using the same "operation parameters".
  - Accessing the same target using the same "operation parameters" on different *devices*.
  - Accessing the same target using the same "operation parameters" in different *geographical locations*.
  - Accessing the same target using the same "operation parameters" across different *networks*.

- Operation: Open "Settings → Database" and then "Save operation to:"

  <img width="600" height="504" alt="image" src="https://github.com/user-attachments/assets/afa47fe0-c3c9-40d3-9c7c-190340e09ab9" />

  - Sharing via files
    - "Operation parameters" are saved as files with the extension ".rrc" in "My Documents/Rabbit/RabbitRemoteControl/share/". Users can share the ".rrc" files to share "operation parameters".
    - Open ".rrc" file from "Menu → Operate → Open rabbit remote control file":

      <img width="502" height="467" alt="image" src="https://github.com/user-attachments/assets/9429b13d-2213-4607-8582-e9a92b1276fd" />

  - Sharing via database
    - Users only need to use the same database to share "operation parameters".

      <img width="590" height="526" alt="image" src="https://github.com/user-attachments/assets/f329d948-611f-464a-8803-a060116ec0b1" />

- [Security](#security-of-sharing-operation-parameters)

## Security

- Security levels:
  - High
  - Medium
  - Low

### Password Security
The security level of passwords is "High".

Passwords are encrypted before being saved to files or databases.

- Operation: Open **Settings → Plugins**  

  <img width="600" height="510" alt="image" src="https://github.com/user-attachments/assets/95689d9a-8b1c-4191-bcd4-af5eb3fc8964" />

  - Save the password to the system's **"credential manager"**
    - Feature: The "password" is stored separately in **"Credential Manager"** and is not saved together with other "operation parameters".
    - Usage condition: Assumes that the local logged-in user's system environment is secure.  
  - Save the encrypted password in the settings. Use **"Encryption Key"** to encrypt the "password".
    - Feature: The "password" is stored together with other "operation parameters" after encryption.  
    - Usage conditions:  
      - No specific usage conditions.  
        - Must set the **"Encryption Key"**.
      - Assumes that the local logged-in user's system environment is secure.  
        - **"Encryption Key"** can be set to empty, the program will automatically generate a random **"Encryption Key"** to encrypt the "password". 

## Security of sharing "operation parameters"

The security level of "operation parameters" is "medium".

Sharing is decided by the user. For detailed operations, see: [Sharing 'operation parameters'](#sharing-operation-parameters)

- Sharing via file: Users need to ensure that their file-sharing method is secure (or can accept a "medium" data leakage risk) to use it.  
- Sharing via network database: Because the security of accessing databases over the network is relatively weak, users need to ensure that their usage environment is secure (or can accept a "medium" data leakage risk) to use it.