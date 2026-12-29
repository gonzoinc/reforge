# Support and contributions

Check the [version-specific guides](https://reforge.gonzoinc.com/support/) first. For warranty claims or a unit that does not respond, use the email address on your warranty card. For suspected vulnerabilities, follow the [security policy](SECURITY.md).

Before you open a new issue, search [existing issues](https://github.com/gonzoinc/reforge/issues). Remove the `is:open` filter to include closed reports. Enter your edition and the exact error message or a short description of the problem. Check matching reports for a solution.

## Choose a form

- [General support](https://github.com/gonzoinc/reforge/issues/new?template=general-support.yml). Describe your setup and where you need help. Use this form if your exact version is missing or you cannot get a log.
- [Hardware or application issue](https://github.com/gonzoinc/reforge/issues/new?template=bug-report.yml). Include Basic or Advanced, the serial number from the unit, the exact app and firmware versions, and a diagnostic log. List the steps, the expected result, the actual result and any error message.
- [Feature request](https://github.com/gonzoinc/reforge/issues/new?template=feature-request.yml). Explain the problem, your current workaround and how the proposed change would help.

## Find the log

In version 1.1.1, each edition reuses one file named `Reforge.log`.

1. In Basic, select **About Reforge**. In Advanced, select the Reforge logo.
2. In **About Reforge**, select **Open log folder** beside the app version.
3. Review `Reforge.log` before you attach it to the issue.

You can also paste the folder path for your edition into the File Explorer address bar and press Enter.

- Basic — `%LOCALAPPDATA%\Reforge\Logs\Basic`
- Advanced — `%LOCALAPPDATA%\Reforge\Logs\Advanced`

In earlier versions, select **Copy full log** under **Update log** in Basic. For an Advanced transfer error, expand **Upload details**. Paste only the relevant error after you remove private information. If no log is available, use **General support**.

## Keep private information out of public tickets

**GitHub issues and their attachments are public.** Check all text, screenshots and files before you post. Remove personal information, order numbers, credentials, private keys, local paths and device IDs from the copy you share. Do not attach confidential files. For a diagnostic report, attach only the reviewed `Reforge.log` from the affected edition.

## Code Contributions

Application source code is not published in this repository, and code pull requests are not currently accepted. Opening an issue does not grant access to private source or development material.

Documentation corrections may be proposed through an issue. Contribution policies may be expanded if the project publishes additional materials later.

## Submitted Material

Only submit text, screenshots, logs, and other material that you created or have permission to share. By submitting material to a public issue, you permit the project owner to reproduce, quote, adapt, and use it to investigate, document, and correct the reported problem.
