# Cisco Enterprise Phone Features and Shortcuts on FreePBX or Asterisk

A community project documenting useful features, shortcuts, XML configuration examples, and provisioning notes for Cisco Enterprise IP Phones used with FreePBX or Asterisk.

The project includes configurations that have been tested on real phones, along with additional models and community test results as they become available.

## About This Project

Cisco Enterprise IP Phones can support useful features beyond basic calling, but getting those features working with a third-party PBX can require model-specific configuration and provisioning files.

This project brings those notes and examples together in one place. It is intended to help FreePBX and Asterisk users understand what a configuration does, find the files for a supported phone model, and adapt the examples to their own provisioning setup.

The project is independent and community-maintained. It is not an official Cisco, Sangoma, FreePBX, or Asterisk project.

## What Can You Do With This Project?

Depending on the phone model and firmware, the examples and guides in this repository can help you:

- Configure or enable phone features such as Call History.
- Enable Missed Calls, Received Calls, and Placed Calls.
- Enable built-in voicemail services.
- Configure phone features and shortcuts.
- Learn where Cisco XML provisioning files belong on a PBX server.
- Use model-specific examples as a starting point for your own phone configuration.
- Share test results so other users can see which models and firmware versions have been confirmed to work.

**Important:** Not every feature or XML file works on every Cisco model. A file in this repository should only be considered confirmed for the model and firmware listed in its test results.

## Tested Cisco Models

| Cisco Model | Tested Feature | Result |
| ----------- | -------------- | ------------------- |
| Cisco 8961 | Call History | Successfully tested |
| Cisco 8861 | Call History | Successfully tested |

**Other Cisco models coming soon in the future!**

## Cisco Phone Series Roadmap

The following Cisco Enterprise IP Phone series are planned for additional testing and documentation.

| Cisco Phone Series | Status |
| ------------------ | ------ |
| Cisco 8800 Series | Additional models coming soon — Cisco 8861 tested |
| Cisco 8900 Series | Additional models coming soon — Cisco 8961 tested |
| Cisco 9900 Series | Coming soon |

Additional Cisco models, features, shortcuts, and community testing results will be added as testing continues.

Only configurations confirmed to work will be marked as successfully tested.

## Repository Contents

The repository is organized by phone model. For example:

```text
Cisco-Enterprise-Phone-Features-and-Shortcuts/
├── README.md
├── Cisco-8961/
│   └── phoneServices.xml
├── Cisco-8861/
│   └── phoneServices.xml
├── Examples/
│   └── example-configuration.xml
└── LICENSE
```

The actual files and folder names may change as the project grows. Use the folder for your exact phone model when one is available. Do not assume that another model's file is compatible.

## Before You Start

You will need:

- A Cisco IP phone running compatible Enterprise SIP firmware.
- A working FreePBX or Asterisk installation.
- A TFTP, HTTP, or HTTPS provisioning service that the phone can reach.
- Access to the server's provisioning directory.
- The correct configuration files for your specific Cisco phone model.

Back up your existing phone configuration before changing it. Make changes to one test phone first.

## How to Put the Files on Your Phone System

The files in this repository are provisioning examples. They are not installed into the Asterisk program directory.

1. Open this GitHub repository.
2. Open the folder matching your Cisco phone model.
3. Download the relevant XML file.
4. Connect to your FreePBX or Asterisk server using SSH, WinSCP, or your preferred file management method.
5. Navigate to your phone's provisioning directory.
6. Locate your existing Cisco phone configuration file.
7. Create a backup of your existing configuration.
8. Add the relevant XML configuration to your existing phone configuration.
9. Save the updated configuration file.
10. Restart your Cisco phone or reload its configuration.
11. Test the feature and confirm that it works.

## Where to Put the Files on FreePBX

For a standard FreePBX TFTP provisioning setup, the directory is commonly:

```text
/tftpboot/
```

Cisco Enterprise phone configuration files typically follow this naming format:

```text
SEPXXXXXXXXXXXX.cnf.xml
```

Replace `XXXXXXXXXXXX` with your Cisco phone's MAC address, without colons or spaces.

For example:

```text
/tftpboot/SEPXXXXXXXXXXXX.cnf.xml
```

Locate the configuration file for your specific Cisco phone and add the relevant XML configuration from this repository.

**Important:** The `/tftpboot/` directory must be configured as your TFTP server's root directory. Some installations may use a different provisioning directory.

## Where to Put the Files on Asterisk

Asterisk itself does not define one universal directory for Cisco phone provisioning files.

A commonly used TFTP provisioning directory is:

```text
/tftpboot/
```

Place or modify your Cisco phone configuration files in the directory that your TFTP service actually serves to the phones.

Do not place the XML files in the Asterisk source, binary, or configuration directories just because the PBX runs Asterisk.

**Note:** Asterisk does not automatically provide TFTP provisioning. A separate TFTP service must be installed and configured.

If you use HTTP or HTTPS provisioning instead of TFTP, use the directory configured for your provisioning service.

## How to Enable Call History

Call History has been successfully tested on the following Cisco Enterprise IP Phones:

- Cisco 8961
- Cisco 8861

The tested configuration includes the following built-in phone services:

- Voicemail
- Missed Calls
- Received Calls
- Placed Calls

Open the `phoneServices.xml` example for your Cisco phone model.

The following XML configuration was used for the tested phone services:

```xml
<phoneServices useHTTPS="false">
    <provisioning>2</provisioning>

    <phoneService type="2" category="0">
        <name>Voicemail</name>
        <url>Application:Cisco/Voicemail</url>
        <vendor></vendor>
        <version></version>
    </phoneService>

    <phoneService type="1" category="0">
        <name>Missed Calls</name>
        <url>Application:Cisco/MissedCalls</url>
        <vendor></vendor>
        <version></version>
    </phoneService>

    <phoneService type="1" category="0">
        <name>Received Calls</name>
        <url>Application:Cisco/ReceivedCalls</url>
        <vendor></vendor>
        <version></version>
    </phoneService>

    <phoneService type="1" category="0">
        <name>Placed Calls</name>
        <url>Application:Cisco/PlacedCalls</url>
        <vendor></vendor>
        <version></version>
    </phoneService>
</phoneServices>
```

Add the `phoneServices` section inside the existing `device` section of your Cisco phone's `SEPXXXXXXXXXXXX.cnf.xml` configuration file.

If your configuration already contains a `phoneServices` section, update or merge the existing section rather than creating a duplicate.

Save the configuration and restart your Cisco phone.

**Important:** The `phoneServices.xml` file provided in this repository is a configuration example, not a complete Cisco phone configuration. Simply uploading it to `/tftpboot/` will not automatically enable Call History.

Do not replace your entire working phone configuration with this example.

## Troubleshooting

If the feature does not appear on your Cisco phone:

- Verify that your phone is running Enterprise SIP firmware.
- Verify that you are using the correct configuration file for your phone's MAC address.
- Confirm that your phone can reach the provisioning server.
- Check that the XML configuration is valid.
- Make sure there are no duplicate `phoneServices` sections.
- Confirm that your phone has downloaded the updated configuration.
- Restart the phone if necessary.
- Restore your backup if the phone stops working correctly.

A factory reset should not normally be required to apply these configuration changes.

## Compatibility

Compatibility may vary depending on:

- Cisco phone model and phone family.
- SIP firmware version.
- Phone configuration and enabled services.
- TFTP, HTTP, or HTTPS provisioning method.
- PBX platform and provisioning setup.

A successful test on one model does not guarantee that the same file will work on another model.

## Testing and Community Contributions

Have a Cisco Enterprise IP Phone configuration or feature that works?

Contributions and testing results are welcome!

Please include:

- Cisco phone model.
- SIP firmware version.
- Feature tested.
- PBX platform (FreePBX or Asterisk).
- Provisioning method (TFTP, HTTP, or HTTPS).
- Configuration method.
- Testing results.

Only configurations confirmed to work should be marked as successfully tested.

Before sharing files, remove private credentials, SIP passwords, SSH passwords, personal MAC addresses, public IP addresses, private network details, and other sensitive information.

Use placeholders such as:

- `YOUR_EXTENSION`
- `YOUR_PBX_ADDRESS`
- `YOUR_PASSWORD`
- `YOUR_MAC_ADDRESS`

### Experimental Compatibility

The `phoneServices.xml` configuration may also work on other Cisco Enterprise IP Phone models, including the Cisco 8811, 8841, 8845, 8851, and other compatible models.

However, compatibility has not yet been confirmed on these additional models.

Users are welcome to test the existing configuration on other Cisco phones and share their results.

**Important:** Successful testing on one Cisco phone model does not guarantee compatibility with another. Results may vary depending on the phone model, SIP firmware version, and supported XML services.

Only confirmed working configurations will be listed as successfully tested in this repository.

## Disclaimer

This is an independent community project. It is not affiliated with, endorsed by, or sponsored by Cisco Systems, Sangoma Technologies, or the Asterisk project.

Use the examples carefully and keep a backup of your working configuration. You are responsible for testing changes in your own environment.

## Project Status

**Active Development — More Cisco Models, Features, Shortcuts, Documentation, and Community Testing Results Coming Soon!**
