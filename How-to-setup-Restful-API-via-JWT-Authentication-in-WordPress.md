1. Download and install [JWT Authentication for WP REST API](https://en-nz.wordpress.org/plugins/jwt-authentication-for-wp-rest-api/) plugins.
2. Add the secret key, edit your wp-config.php file and add a new constant called JWT_AUTH_SECRET_KEY, this secret key must be unique and never revealed.

`define('JWT_AUTH_SECRET_KEY', 'your-top-secret-key');`

3. Make sure adding below two lines in .htaccess file if using Apache.

![](https://user-images.githubusercontent.com/6334728/75751327-19a06200-5d8b-11ea-81a3-ee189e38f5c3.png)