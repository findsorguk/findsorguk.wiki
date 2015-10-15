The important log files for the system are for apache and tomcat7.

### Apache2

    cd /var/log/apache2

The error and access log names were set during your vhost configuration. So to view latest output:

    tail -f /var/log/apache2/accessLogName

or

    tail -f /var/log/apache2/errorLogName

### Tomcat7

    cd /var/log/tomcat7

The catalina.out log file is the important one and should rotate according to logrotate configure. You can view the latest output via:

    tail -f /var/log/tomcat7/catalina.out