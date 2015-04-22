Generate files needed for running PHPUnit tests.
`wp scaffold plugin-tests wp-plugin-youtube-gallery`
***
install the environment (From the plugin directory)
`bash bin/install-wp-tests.sh izenbridge2_test root 'mysqlpassword' localhost latest`
***
run the tests (From the plugin directory)
`phpunit`