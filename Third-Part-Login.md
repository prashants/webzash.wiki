Webzash supports authenticating against other third part systems.

Steps to enable third party login support (Eg : Joomla)

1. Edit app/Plugin/Webzash/Config/config.php set the following values 

    Configure::write('Webzash.ThirdPartyLogin', TRUE);
    Configure::write('Webzash.ThirdPartyLoginSystem', 'Joomla');

2. Edit app/Plugin/Webzash/Lib/JoomlaAuth.php and setup the following joomla database details from line no 28 to 38

  define("JOOMLA_PATH", "FULL_FILESYSTEM_PATH_TO_JOOMLA_SETUP");
  define("JOOMLA_DB_HOSTNAME", "");
  define("JOOMLA_DB_NAME", "");
  define("JOOMLA_DB_USERNAME", "");
  define("JOOMLA_DB_PASSWORD", "");
  define("JOOMLA_DB_USER_TABLE", "");
  define("JOOMLA_SITE_URL", "");
  define("JOOMLA_LOGIN_URL", "");
  define("JOOMLA_LOGOUT_URL", "");

Thats it.