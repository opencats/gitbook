# Vital Security: Restrict access to upload folders (.htaccess)

OpenCATS validates attachment extensions server-side, but the web server must also prevent uploaded files from executing and prevent direct access to private attachments.

## Attachments must be served through OpenCATS

The 0.13.1 release requires direct HTTP access to both `attachments/` and `upload/` to be denied. Download attachments through OpenCATS so authentication and authorization checks run. Do not replace this restriction with `Require all granted` for document extensions: that would expose private files outside the application's permission checks.

For Apache 2.4, the equivalent virtual-host configuration is:

```apache
<Directory /var/www/html/opencats/attachments>
    AllowOverride None
    Options -ExecCGI -Indexes
    Require all denied
</Directory>
<Directory /var/www/html/opencats/upload>
    AllowOverride None
    Options -ExecCGI -Indexes
    Require all denied
</Directory>
```

Adjust the path to the real installation directory. This blocks HTTP access; the PHP process must still have filesystem access to read and write attachments. If relying on the shipped `.htaccess` instead, Apache must allow its directives to take effect.

## Upload staging directory

Deny direct HTTP access to `upload/`, including any aliases. PHP must retain the filesystem access needed for import workflows. Keep the restrictions supplied with the release, or enforce the equivalent in the virtual host.

## Nginx and other servers

Nginx does not read `.htaccess`. Add equivalent rules to its configuration. For an installation at `/opencats/`, this location denies direct attachment requests and takes precedence over generic PHP regex locations:

```nginx
location ^~ /opencats/attachments/ {
    deny all;
}
location ^~ /opencats/upload/ {
    deny all;
}
```

Adjust the URL prefix, including removing `/opencats` for a root installation. Check aliases and all PHP routing rules. Remove any legacy direct-access exception for backup progress. The application provides authorised downloads and progress through PHP. Live backup progress requires PHP to process a poll while the backup request runs. Follow the [release's deployment guidance](https://github.com/opencats/OpenCATS/blob/v0.13.1/README.md#attachment-storage-on-custom-web-servers) for custom servers. The repository's development Docker configuration should not be assumed to provide a hardened production deployment.

## Allowed attachment extensions

The attachment validation list includes the following extensions:

```text
bmp, csv, doc, docx, heic, jpeg, jpg, msg, odg, odt, pages, pdf, png, ppt, pptx, rtf, tiff, wpd, wps, xls, xlsx, xps
```

This describes attachment validation, not permission to make those files publicly accessible.

## Filesystem permissions

Give the PHP/web server account only the filesystem access it needs. For example, from the installation directory on an Ubuntu system using `www-data`:

```bash
sudo chown -R www-data:www-data upload attachments
sudo chmod 770 upload attachments
```

Avoid world-writable permissions. Filesystem access and HTTP access are separate controls.

## Verify the deployment

* Upload an allowed document and download it through OpenCATS as an authorized user.
* Confirm direct HTTP access to both storage directories is denied.
* Confirm a user without the relevant record permission cannot download it through OpenCATS.
* Confirm invalid script uploads are rejected and files in upload directories cannot execute.
* Check web server logs for unexpected denials, then retest bulk imports if used.

Reference the versioned [attachment restrictions](https://github.com/opencats/OpenCATS/blob/v0.13.1/attachments/.htaccess), [upload restrictions](https://github.com/opencats/OpenCATS/blob/v0.13.1/upload/.htaccess), and [attachment validator](https://github.com/opencats/OpenCATS/blob/v0.13.1/lib/Attachments.php) when comparing your configuration.
