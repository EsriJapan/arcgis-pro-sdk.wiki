```text
Language:      C#
Subject:       Framework
Contributor:   ArcGIS Pro SDK Team <arcgisprosdk@esri.com>
Organization:  Esri, https://www.esri.com
Date:          11/05/2026
ArcGIS Pro:    3.8
IDE:           Visual Studio 2026, Visual Studio Code
```

ArcGIS Pro addin, configurations, and plug-in archive files can be digitally signed to improve security in cases where they are published and shared among users. With digitally signed add-in/configuration/plug-in files, you can confirm the source of the file and verify that the original file contents were not modified after the signature was applied. However, the presence of a digital signature does not signify that the archive is free of program errors.

Once the archive has been digitally signed, modifying or removing any of its contents, regardless of type, breaks the digital signature. Broken file signatures are prominently indicated in the user interface when installing add-in/configuration/plug-in files, and when reviewing add-ins via the Pro Add-In Manager.

Every digital signature is linked to a standard ITU X.509 digital certificate that is used to apply the signature during the signing process. By default, signing with a digital certificate only ensures the installer that the content of the signed archive file didn't change since it was signed, but the installer can't be sure of the real identity of the publisher. To be sure of the publisher’s identity, the add-in author must use a trusted digital certificate issued by a Commercial Certification Authority (such as DigiCert, Thawte, or Geotrust).  These types of certificates provide a trustworthy signature. Signed add-in/configuration/plug-in archive files published by Esri fall into this category.

**Important Note regarding FIPS 140 Level 2, Common Criteria EAL 4+ June 1, 2023**

If you are using a trusted Digital Certificate issued by a Commercial Certification Authority on or after 06/01/23 to sign your add-ins, please note that there are changes to the code signing process. As of June 1, 2023, industry standards changed to require private keys for standard code signing certificates to be stored on Hardware Security Modules (HSMs) (or cloud HSMs) certified as FIPS 140 Level 2, Common Criteria EAL 4+, or equivalent. This change strengthens private key protection for code signing certificates and aligns it with EV (Extended Validation) code signing certificate private key protection.  

In order to sign an add-in using certificates stored on an HSM refer to: 
[Code signing using certificates stored in a windows certificate store](#code-signing-using-certificates-stored-in-a-windows-certificate-store)

**In this topic**

Unless otherwise indicated, and to avoid unnecessary repetition, the term "add-in" shall be used in the remainder of the document to collectively refer to either add-in, configuration, or plug-in archive files.

* [Signed addins in the enterprise](#signed-addins-in-the-enterprise)
* [Configure security policies for addins using the ArcGIS Pro installation program](#configure-security-policies-for-addins-using-the-arcgis-pro-installation-program)
* [Configure security policies for addins using ArcGIS Pro](#configure-security-policies-for-addins-using-arcgis-pro)
* [Installing addins and with digital signatures](#installing-addins-with-digital-signatures)
* [Applying digital signatures to an addin](#applying-digital-signatures-to-an-addin)
   * [Code signing using certificates stored in a windows certificate store](#code-signing-using-certificates-stored-in-a-windows-certificate-store)
       * [Code signing using certificates stored in an AWS CloudHSM](#code-signing-using-certificates-stored-in-an-aws-cloudhsm)
   * [Code signing using certificates stored in an Azure Key Vault](#code-signing-using-certificates-stored-in-an-azure-key-vault)
   * [Code signing using certificates stored in a Personal Information Exchange (.pfx) File (Deprecated)](#code-signing-using-certificates-stored-in-a-personal-information-exchange-pfx-file-deprecated)
* [Integrate code signing of addins into your Visual Studio build process](#integrate-code-signing-of-addins-into-your-visual-studio-build-process)

***

## Signed addins in the enterprise

To keep an enterprise network secure from unauthorized use, system administrators have the ability to restrict files (executables, scripts, and so on) that can be deployed throughout the enterprise to include limiting the type of add-ins that are used in ArcGIS Pro. To configure Pro add-in security restrictions, ArcGIS Pro uses a set of Windows registry entries that can only be controlled by an administrator. The following restrictions can be enforced starting with the least secure option:

* Load all add-ins regardless of whether they have digital signatures.
* Only load and use add-ins that are digitally signed by a trusted certificate authority.
* Only load and use addins that have been published by Esri.
* Only load addins from the administrator folders and all addins published by Esri.
* Do not load or execute addins in this application.
* Load addins only from the administrator folders

## Configure security policies for addins using the ArcGIS Pro Installation program

Organizations will sometimes need to deploy policies within their network to load only certain type of addins. This can be done by executing the ArcGIS Pro installation program with a command line switch.  Note: You need admin rights to perform this task.

Refer to <a href="https://doc.esri.com/en/arcgis-pro/latest/get-started/arcgis-pro-installation-administration.html" target="_blank">this link</a> to run Pro installation program with the appropriate command line switches in order to configure the add-in deployment security policies.

## Configure security policies for addins using ArcGIS Pro

The Add-In Manager dialog box—accessible from ArcGIS Pro, by clicking  Project > Add-In Manager—displays a list of all the add-in files currently installed on the user’s machine (configurations and plug-ins are not shown).

Along with other add-in file information, the digital signature status displays in the area indicated in the following screen capture:

![Add-in-manager](https://Esri.github.io/arcgis-pro-sdk/images/Digitallysignedaddins/add-in-manager.png)

The signature status is determined as shown in the following table and applies to all add-ins, configuration, and plug-ins equally:

Status  | Description
------------- | -------------
None  | The selected addin file does not contain any digital signatures.
Un-trusted  | The digital signature applied to the addin file is not from a trusted source.
Invalid  | The digital signature has been invalidated due to manipulation of the addin file contents, or the certificate has expired.
Authenticated  |The file is digitally signed with a signature that is valid and from a trusted source.

On the Options tab of the Add-In Manager dialog box, users can view and change options concerning how add-in file security is handled. The options, ranging from most secure to least secure, are as follows:
* Load only Esri provided addins (most secure)
* Require addins to be digitally signed by a trusted publisher
* Load all addins without restrictions (least secure)

![add-in-manager-options.png](https://Esri.github.io/arcgis-pro-sdk/images/Digitallysignedaddins/add-in-manager-options.png)

Users without administrator privileges cannot modify these settings in a way that makes 
the system less secure than the settings an administrator has already established on 
the machine. Options that are not available to non-administrators are disabled on this tab.

## Installing addins with digital signatures

Although add-ins can be installed by copying them to an appropriate well-known folder, doing so without first verifying the source and contents of the file is not recommended. Double-clicking an add-in file link (or configuration or plug-in) from within a web browser, an email client, or Windows Explorer automatically opens the Esri ArcGIS Add-in Installation Utility dialog box. 

![Add-Installation Utility](https://Esri.github.io/arcgis-pro-sdk/images/Digitallysignedaddins/dig-sign-install.png)

This dialog box displays pertinent add-in information, such as its name, date, author, version, and description. If the add-in file is digitally signed, signature information also displays in this dialog box. If any of the presented information is unsatisfactory, the installation process can be cancelled by the user and the add-in file will not be installed.

Add-in files can be signed with more than one digital signature, depending on the internal policies of the authoring organization. Within the digital signature area of the Esri ArcGIS Add-in Installation Utility dialog box, the signer, date stamp, and validity of the selected signature display with information on whether the associated certificate is from a trusted source. Detailed information on the selected signature’s certificate can be displayed by clicking the Show Certificate button.

A secure add-in file must have at least one digital signature that is valid and trusted. An invalid signature indicates that the contents of the file have been modified in some way since the signature was applied.

## Applying digital signatures to an addin

The utility, ArcGISSignAddIn.exe, is provided in the ArcGIS Pro installation folder and can be used to sign addins. ArcGISSignAddIn.exe can also be used to view or remove existing digital signatures.

To use this utility to code sign your addins, you must have a standard ITU X.509 digital certificate stored using the following two options:

* Windows Certificate Stores. Windows stores certificates locally on the computer in a storage location called the certificate store. A certificate store often has numerous certificates, possibly issued from a number of different certification authorities (CAs).
    * Starting on June 1, 2023, a digital certificate issued by a Commercial Certification Authority (such as DigiCert, Thawte, or Geotrust) will be stored on a Hardware Security Module, HSM or cloud HSM, certified as FIPS 140 Level 2, Common Criteria EAL 4+ compliant, or equivalent. Certificates are typically imported into the "[Current user certificate store](https://learn.microsoft.com/en-us/windows-hardware/drivers/install/local-machine-and-current-user-certificate-stores)" from an HSM. 
* Azure Key Vault.
* Personal Information Exchange (.pfx) file*. (Not supported)

The following sections walk through the process of using the ArcGISSignAddIn.exe to code sign your add-in referencing a digital certificate stored in the Windows Certificate Store (to include from an HSM certified as FIPS 140 Level 2), in an Azure Key vault or a Personal Information Exchange (.pfx) file*.

&#42;Once the validity of your certificate stored in your pfx expires, you will need to switch to a certificate stored on an HSM certified as FIPS 140 Level 2, Common Criteria EAL 4+, or equivalent.

### Code signing using certificates stored in a Windows Certificate Store

ArcGISSignAddIn.exe can be used to sign your addin with a code signing certificate stored in your Windows Certification Store. This includes certificates you create yourself for personal use and certificates issued by a reputable third-party certificate authority (CA).

Starting on June 1, 2023, trusted digital certificates issued by a Commercial Certification Authority (such as DigiCert, Thawte, or Geotrust) will require private keys for standard code signing certificates to be stored on hardware certified as FIPS 140 Level 2, Common Criteria EAL 4+, or equivalent. Digital certificates issued by commercial certification authorities on HSMs or cloud HSMs can be imported into your computer's certificate store (the imported certificate will **_not_** contain the private key, that remains on the HSM). For example, if you have a certificate issued by DigiCert, you can use the DigiCert Certificate Utility to import a certificate from the HSM into your windows computer's certificate store. Imported digital certificates from HSMs are typically visible in the **Current User section of your machine's Windows Certificate Sore**. At this point, you will be able to run ArcGISSignAddIn.exe to sign your addin. ArcGISSignAddIn.exe can be run in "UI Mode" or in "Command line Mode" to sign your addins using this certificate (or any other valid certificate in the computer's certificate store).

**Important:**<br/>
If your digital certificate's key is stored in a cloud based HSM such as AWS, you must ensure that the associated digital certificate is imported into your computer's certificate store. Follow the instructions provided by your cloud vendor to import the certificate into your computer's certificate store and to link the key from the HSM to the certificate. Once the certificate is imported and linked to the key, you can use ArcGISSignAddIn.exe to sign your addin.  
<br/>
If your digital certificate key is stored in an Azure Key Vault, see the instructions below on how to use it.

### Code signing using certificates stored in an AWS CloudHSM  

Here is an example workflow where the digital certificate's key file is stored on an AWS CloudHSM:
* On the Windows signer machine, install the AWS CloudHSM KSP client pieces. The KSP is what lets Windows crypto tools (Ex: Esri's ArcGISSignAddIn.exe) talk to the key stored in CloudHSM. [AWS Document](https://docs.aws.amazon.com/cloudhsm/latest/userguide/ksp-library-install.html)
* Configure the client so it can reach your AWS CloudHSM cluster. [AWS document](https://docs.aws.amazon.com/cloudhsm/latest/userguide/cluster-connect.html#connect-how-to)
* Before Esri's ArcGISSignAddIn.exe can use the HSM-backed key, set the credentials for the KSP. AWS recommends Windows Credential Manager over environment variables. [AWS Document](https://docs.aws.amazon.com/cloudhsm/latest/userguide/ksp-library-authentication.html)
* Import your digital certificate into your local machine or user certificate store. A recommended approach is to use [Microsoft's certutil](https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/certutil) command-line utility to install the certificate. For example, if your certificate is called AcmeInc.crt, here is the command to use.
    ```
    certutil -addstore "My" C:\Certs\AcmeInc.crt  
    ```
* You are now ready to use ArcGISSignAddIn.exe in UI mode or command-line mode to sign your add-in with the certificate stored in your local machine or user certificate store.

**ArcGISSignAddIn.exe: UI Mode** <br/>
Double click the ArcGISSignAddIn.exe from the bin folder of your ArcGIS Pro installation location. This launches the wizard that will guide you through the process of code signing your add-in.

* Select the .esriAddinX file that you want to sign. Click Next.
* Pick the certificate you want to use from the Windows Certificate store*
* You may be prompted for a password to complete the signing process (if a login credential has not been cached)
* Click Finish.

**Note:** Starting in ArcGIS Pro 3.6, when launched in the UI mode, ArcGISSignAddIn.exe allows you to access the digital certificates stored in the your local machine store if you run it as an administrator. 

![RunAsAdministrator.png](https://Esri.github.io/arcgis-pro-sdk/images/Digitallysignedaddins/RunAsAdministrator.png)

The UI mode of ArcGISSignAddIn.exe will display the digital certificates stored in the Current User store by default. If you have digital certificates stored in your local machine store, you must run the tool as an administrator to be able to switch store location to the Local Machine and use ArcGISSignAddIn.exe to sign your add-in with certificates in any of those stores.  

![UI-Mode.png](https://Esri.github.io/arcgis-pro-sdk/images/Digitallysignedaddins/UI-Mode.png)

UI when running as administrator:  

![UI-ModeAdmin.png](https://Esri.github.io/arcgis-pro-sdk/images/Digitallysignedaddins/UI-ModeAdmin.png)

&#42;If you are using a certificate imported from an AWS HSM, the AWS HSM **must be connected to the physical machine** on which the signing is being performed to provide the necessary private key to complete the signing process. An AWS HSM will perform in a similar fashion via a secure connection. To disable any password prompt, please refer to the instructions provided by your Digital Certificate vendor on how to cache user/pwd credentials**.

**ArcGISSignAddIn.exe: Command line Mode** <br/>
Use the ArcGISSignAddIn.exe `/n` command line parameter. Pass in the "Issued To" value of your certificate as seen in the Windows Certificate Store as the /n command line parameter value. This value can also be a substring of the entire "Issued To" value, however, if _multiple_ certificates share the same substring value chosen, then ArcGISSignAddIn.exe will use the first certificate in the store with a substring that matches the passed-in value. The "Issued To" value of your certificate can be found by viewing your certificate in the Certificate Manager Tool (certmgr.exe). You can reference _any_ certificate stored on your local machine and user Windows Certificate Store, including a certificate imported from your Hardware Security Module (HSM) or a cloud based HSM such as AWS and Azure vault (see the AWS and Azure sections below).

In the example below, the Issued To value of the certificate to be used for signing is "Environmental Systems Research Institute, Inc" in the Windows Certificate Store.

![IssuedTo.png](https://Esri.github.io/arcgis-pro-sdk/images/Digitallysignedaddins/IssuedToValue.png)

In the code snippet below, the Issued To value passed in to the /n command line is the substring "Acme" .

```
"C:\Program Files\ArcGIS\Pro\bin\ArcGISSignAddIn.exe" <FullPath-To-EsriAddinX>\AcmeAddin.esriAddinX /n:"Acme"
```

Same as when using ArcGISSignAddin.exe interactively, via its UI, you may be prompted to enter a password when you sign your addin especially if the certificate was imported from an HSM. Also, same as in the interactive process, the HSM **must be connected to the physical machine** on which the signing is being performed to provide the necessary private key to complete the signing process and/or a cloud-based HSM would likewise need a secure connection to the machine. To disable the password prompt, please refer to the instructions provided by your Digital Certificate vendor for caching user/pwd credentials**.

### Code signing using certificates stored in an Azure Key Vault

Starting with ArcGIS Pro 3.6, the ArcGISSignAddin.exe tool supports signing addins from the command-line with a certificate stored in an Azure Vault.

Note: As mentioned before ArcGIS Pro's Add-in Manager will authenticate the validity of an add-in's digital signature. Starting at ArcGIS Pro 3.6, the Add-In Manager can validate add-ins that have been signed with a certificate stored in the Azure Key Vault. ArcGIS Pro 3.5 or lower will not validate any add-ins that are signed with a certificate stored in the Azure Key Vault.

#### Setting up an Azure Key Vault ####
Here are example instructions on how to set up an Azure Key Vault to be used as certificate store for signing addins.
* Log into [Azure Portal](https://portal.azure.com) as a user with sufficient rights to create resources and services (likely an Azure administrator).  
* Create a new resource of type Microsoft Key Vault:
    * Use the appropriate Azure subscription if you have access to more than one.
    * Use an existing resource group or create a new one (For Example: `CodeSigning`)
    * In the instance details section, provide:
        * a key vault name (For Example:  `CodeSigning`)
        * a region that's relevant to you (For Example: `West US`)
        * a pricing tier - **Premium** is required for HSM backed keys
* Choose the recovery options relevant to your use case or required by your organization.
* Click Next to set the role-based access control (RBAC) in the Access Configuration page.
* Click Next to configure the vault security. 
* Review and create the key vault. Screenshots to illustrate these steps are given below.
    ![AzureKeyVault.png](https://Esri.github.io/arcgis-pro-sdk/images/Digitallysignedaddins/AzureKeyVault.png)
    Note: Refer to [Get started with Key Vault certificates](https://learn.microsoft.com/en-us/azure/key-vault/certificates/certificate-scenarios) for detailed instructions for this process.
* The key vault is now ready to add the certificate and keys. [Certificate creation methods](https://learn.microsoft.com/en-us/azure/key-vault/certificates/create-certificate) 
* Grant access to the Key Vault so it can be used by the appropriate users. In the Key Vault configuration of the newly created key vault, open the Access control (IAM) and click on "Add role assignment":
![AzureKeyVault-IAM.png](https://Esri.github.io/arcgis-pro-sdk/images/Digitallysignedaddins/AzureKeyVault-IAM.png)  
Add the relevant members to the *Key Vault Certificate User* role (assuming you're using the RBAC security model)

#### Signing an add-in using Azure Key Vault ####
The following steps illustrate how to access your certificate in your Azure Key Vault and sign your add-in.
* [Install the Azure CLI on Windows](https://learn.microsoft.com/en-us/cli/azure/install-azure-cli-windows?view=azure-cli-latest&pivots=winget). 
    <br/>In a command window run: <br/>
    ```
    winget install microsoft.azd
    winget install --exact --id Microsoft.AzureCLI
    ```
* Close the command window and open a new one for the Azure CLI installation to be recognized by the system. Log in to the Azure instance that has the Key Vault configured with a user that has access to the Key Vault. In the new command window run:
    ```
    az login
* Check the login access by running the following command.  Provide the key vault URL in the form of `https://<'key vault name'.vault.azure.net/` (https://CodeSigning.vault.azure.net/, using the "Codesigning" name as the example)
    ```
    az keyvault certificate show --vault-name <Key Vault URL> --name <Certificate Name>
    ``` 
* You are now ready to sign your addins using ArcGISSignAddIn.exe. The following command line syntax can be used to sign your add-in using the certificate and key in your Azure Vault. Based on the naming convention used in this guide's example, key vault URL will be `https://CodeSigning.vault.azure.net/`.
    
    ```
    "C:\Program Files\ArcGIS\Pro\bin\ArcGISSignAddIn.exe" <Full-path-to-add-in-file> /kvu:<your key vault URL>  /kvc:<your certificate name>
    ``` 

### Code signing using certificates stored in a Personal Information Exchange (.pfx) File (Deprecated)

If you are using a code signing certificate issued before June 1, 2023, you can continue to use the Personal Information Exchange (.pfx) Files to sign your add-in or configuration file*. You can also use a .pfx file for self-signed certificates.

To use a .pfx file to sign your addin, ArcGISSignAddIn.exe should be run from the command line. You cannot code sign your addin with a .pfx file using the UI mode of ArcGISSignAddin.exe.

Use the `/c` command line parameter for ArcGISSignAddin.exe. Pass in the full path to your .pfx as the value to this argument. Refer to the code snippet below for an example.

```
"C:\Program Files\ArcGIS\Pro\bin\ArcGISSignAddIn.exe" <Full-Path-To-EsriAddinX-File>\AcmeAddin.esriAddinX /c:C:\DigitalSignatures\my.pfx /p:*** /s"
```

**Important:**<br/>
&#42;Please note that the use of the Personal Information Exchange file generated from Digital Certificates issued by Commercial Certification Authorities is now deprecated for code signing purposes. Once the validity of your certificate stored in your pfx expires, you will need to use certificates stored on HSMs certified as FIPS 140 Level 2, Common Criteria EAL 4+, or equivalent. Refer to the [Code signing using certificates stored in a windows certificate store](#code-signing-using-certificates-stored-in-a-windows-certificate-store) section above in order to switch your code signing mechanism to this approach.

** **Thales SafeNet Authentication Client**  
If your vendor does not directly support configuring your HSM for unattended access, you may be able to use the [Thales SafeNet Authentication client software](https://www.ssltrust.com/help/setup-guides/code-signing-windows-hyperv-usb-token) (please refer to their "Configure the USB dongle for unattended access" section).

On the SafeNet Authentication client software, go to Client Settings > Advanced tab.  Check the “Enabled single logon” checkbox and “Enable single logon for PKCS#11” checkbox. Select “Never” in the “Automatic logoff after token inactivity (in minutes)” drop-down box.

![SafeNetClientUnattendedAccess.png](https://Esri.github.io/arcgis-pro-sdk/images/Digitallysignedaddins/SafeNetClientUnattendedAccess.png)

## Integrate code signing of addins into your Visual Studio build process

The steps below explain how ArcGISSignAddIn.exe can be integrated into your Visual Studio ArcGIS Pro add-in project to sign your add-in during the post build process (substitute configuration or plug-in for "add-ins"):

**Step 1** <br>
Open your ArcGIS Pro add-in project in Visual Studio. Right-click the project context menu and choose Edit Project. <br>
![unload-project.png](https://Esri.github.io/arcgis-pro-sdk/images/Digitallysignedaddins/edit-project.png)

**Step 2**<br>
Add the following lines of code to the bottom of the project file before the closing project tag `</Project>`. 

* The command line used in the snippet references a certificate stored in the Windows Certificate sore.  The value passed to the command line is the 
Digital Certificate's "Issued To" value as seen in the Windows Certificate Store. 
* Confirm that the path to ArcGIS Pro's bin folder matches your installation location.  <br/>
* The signing process may prompt for a password or similar login credential, especially if you are using a certificate imported from an HSM. To disable the password prompt, please refer to the instructions provided by your Digital Certificate vendor for caching user/pwd credentials.

**Note:** In the code snippet below, note that if you are signing an addin, the file passed to ArcGISSignAddIn.exe should be `<AddinName>.esriAddinX`. If you are signing a configuration, the file passed to ArcGISSignAddIn.exe should be `.proConfigX`. If you are signing a plug-in, the file passed to ArcGISSignAddIn.exe should be `.esriPlugin`.

```xml
...
  <Import Project="C:\Program Files\ArcGIS\Pro\bin\Esri.ProApp.SDK.Desktop.targets" 
     Condition="Exists('C:\Program Files\ArcGIS\Pro\bin\Esri.ProApp.SDK.Desktop.targets') AND 
                                                  !Exists('Esri.ArcGISPro.Extensions.targets')" />
  <Target Name="SignAddIn" AfterTargets="PackageArcGISContents">
    <!--Replace substring/certificate name shown in the sample command below with the name/substring for your certificate.
        Use the necessary user/password or relevant credential associated with your certificate as needed. Ensure any required
        HSM is connected to the machine. Confirm that the path to ArcGIS Pro bin folder matches your installation location.-->
    <Exec Command="&quot;C:\Program Files\ArcGIS\Pro\bin\ArcGISSignAddIn.exe&quot; $(TargetDir)$(TargetName).esriAddInX /n:&quot;Acme,Inc.&quot; /s" />
  </Target>
</Project>

```

**Step 3**<br>
Click the Save button to save the project file. Your addin will now be digitally signed whenever you build your project.

Note: Same as when signing addins with ArcGISSignAddin.exe interactively via UI or command line, if you are using a certificate imported from an HSM, the HSM must be connected to the physical machine and/or the cloud based HSM must have a secure connection. To disable the password prompt, please refer to the instructions provided by your Digital Certificate vendor for caching user/pwd credentials**.

Note: Assuming that you still have a valid .pfx file (that hasn't expired yet), you can still continue to use a .pfx file to sign your addin via ArcGISSignAddIn.exe and the "/c" command line parameter option as shown below:

```xml
...
  <Import Project="C:\Program Files\ArcGIS\Pro\bin\Esri.ProApp.SDK.Desktop.targets" 
     Condition="Exists('C:\Program Files\ArcGIS\Pro\bin\Esri.ProApp.SDK.Desktop.targets') AND 
                                                  !Exists('Esri.ArcGISPro.Extensions.targets')" />
  <Target Name="SignAddIn" AfterTargets="PackageArcGISContents">
    <!--Replace the path in the sample command below to your pfx file on disk and use the 
        password that has been assigned to the pfx file.  Confirm that the path to ArcGIS 
        Pro bin folder matches your installation location.-->
    <Exec Command="&quot;C:\Program Files\ArcGIS\Pro\bin\ArcGISSignAddIn.exe&quot; 
            $(TargetDir)$(TargetName).esriAddInX /c:C:\DigitalSignatures\my.pfx /p:*** /s" />
  </Target>
</Project>

```

