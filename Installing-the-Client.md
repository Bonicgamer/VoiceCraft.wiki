# Installing the Client

## IMPORTANT: Download .NET
Note: This ***only*** applies if you are using Windows or Linux.

VoiceCraft relies on .NET 9.0 to be installed if using Windows or Linux.
Go to [The .NET download page](https://dotnet.microsoft.com/en-us/download) and follow the installation steps.

## Downloading the client
Navigate to the [Releases](https://github.com/AvionBlock/VoiceCraft/releases) page and select the latest available version for your operating system.

The downloads are formatted as "VoiceCraft.***Client***.[**OPERATING SYSTEM**].[**CPU ARCHITECTURE**].zip"
*For most users x64 will be fine for "CPU ARCHITECTURE"*

So if you are a Windows user you would download the file `VoiceCraft.Client.Windows.x64.zip`

## Windows
Once downloaded. Extract the `zip` file.

IF YOU HAVE ALREADY INSTALLED THE CERTIFICATE. YOU DO NOT NEED TO DO THIS AGAIN UNLESS THE MSIX INSTALLER CANNOT VERIFY THE CERTIFICATE! If you have already installed the certificate, You can skip this entire part below...

### Installing the certificate
Open the certificate (`.cer`) file.

![Screenshot 2024-03-02 172957](https://github.com/SineVector241/VoiceCraft-MCBE_Proximity_Chat/assets/69619913/0c0e5a11-9c14-4809-a311-ebb9df0af70c)

Next, Click on `Install certificate...`.

![Screenshot 2024-03-02 173116](https://github.com/SineVector241/VoiceCraft-MCBE_Proximity_Chat/assets/69619913/e1a32d79-e115-4e46-a270-04c25f5b2b21)

Select `Local Machine` and click `Next`.

![Screenshot 2024-03-02 173503](https://github.com/SineVector241/VoiceCraft-MCBE_Proximity_Chat/assets/69619913/02d86f75-e384-46c7-8976-527a703d8676)

Select `Place all certificates in the following store` then click on `Browse`, Select `Trusted People` then click on `OK` then click `Next`.

![Screenshot 2024-03-02 174040](https://github.com/SineVector241/VoiceCraft-MCBE_Proximity_Chat/assets/69619913/664846bf-415f-4947-8eec-1167a757830e)
![Screenshot 2024-03-02 174253](https://github.com/SineVector241/VoiceCraft-MCBE_Proximity_Chat/assets/69619913/e7ec4bd2-4cd3-4795-acb1-05338fac41bf)

Click on `Finish`.

![Screenshot 2024-03-02 174633](https://github.com/SineVector241/VoiceCraft-MCBE_Proximity_Chat/assets/69619913/e197dd50-84e0-4953-ad40-13c54e956ac0)

### Installing
Open the installer `.msix` file and click on `Install`

![Screenshot 2024-03-02 180219](https://github.com/SineVector241/VoiceCraft-MCBE_Proximity_Chat/assets/69619913/24916f96-4d7b-4dc2-9854-35986647882f)

![Screenshot 2024-03-02 180236](https://github.com/SineVector241/VoiceCraft-MCBE_Proximity_Chat/assets/69619913/ecf03a14-b86e-4a48-af48-c8fccec31d73)

Once installed, The application should start by itself after the installation however, to start the application again, You can just go to the windows start menu and click on the application.

![Screenshot 2024-03-02 181210](https://github.com/SineVector241/VoiceCraft-MCBE_Proximity_Chat/assets/69619913/178e4fa3-396a-4aac-8d66-2a8cc8a17efc)

## Linux
Once downloaded. Extract the `zip` file.

Simply run the `VoiceCraft.Client.Linux` file.
