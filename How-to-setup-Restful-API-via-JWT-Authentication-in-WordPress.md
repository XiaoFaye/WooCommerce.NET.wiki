1. Download and install [JWT Authentication for WP REST API](https://en-nz.wordpress.org/plugins/jwt-authentication-for-wp-rest-api/) plugins.
2. Add the secret key, edit your wp-config.php file and add a new constant called JWT_AUTH_SECRET_KEY, this secret key must be unique and never revealed.

`define('JWT_AUTH_SECRET_KEY', 'your-top-secret-key');`