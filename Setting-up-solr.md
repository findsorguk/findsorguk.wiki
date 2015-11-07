The system relies on Solr for the search indexes and for the fast and efficient running. To get this working, you will need to have Solr installed on your box. The easiest way to do this, is via the deployment of a .war file off a tomcat7 installation ([follow these instructions to install Tomcat](https://www.digitalocean.com/community/tutorials/how-to-install-apache-tomcat-7-on-ubuntu-14-04-via-apt-get)). We use Solr 4.2 which can be downloaded from the [archives](https://archive.apache.org/dist/lucene/solr/4.2.0/), uncompress your folder of choice and then look for the war file (possibly in the dist subfolder). You will need this in a minute. 

Once you have Tomcat installed, go to your tomcat application manager page. If you are unsure of what to log in with, you may need to set up a user in which case, edit:

    sudo nano /etc.tomcat7/tomcat-users.xml

and add something like the following within the <tomcat-users> tags:

    <role rolename="manager"/>
    <role rolename="admin"/>
    <user username="admin" password="admin" roles="admin,manager"/>

then, 

    sudo service tomcat7 restart

so that it picks up the new settings.

Once on the admin page, look for the section labelled war file to deploy. Click choose file and find your downloaded war file. Once found, click deploy. You should now have solr installed on your box. You now need to get the solr config files into your system.

    cd /home/{username}
    wget https://archive.apache.org/dist/lucene/solr/4.2.1/solr-4.2.1.zip 
    unzip solr-4.2.1.zip
    sudo mv /home/{username}/solr-4.2.1 solr
    sudo mkdir /var/solr/
    sudo cp -r solr/dist/solr.war /var/solr/
    sudo cp -r solr/dist/lib/ /var/solr/lib 
    cd /var/solr/
    sudo git clone https://github.com/findsorguk/findsorguk-solr.git findsorguk
    sudo cp findsorguk/solr.xml.template  /var/solr/solr.xml
    sudo chown -R tomcat7:tomcat7 findsorguk
    sudo nano /var/lib/tomcat7/conf/Catalina/localhost/solr.xml
    cd /var/solr/lib
    sudo wget http://central.maven.org/maven2/org/apache/solr/solr-dataimporthandler/4.2.1/solr-dataimporthandler-4.2.1.jar
    sudo service tomcat7 restart

When editing /var/lib/tomcat7/conf/Catalina/localhost/solr.xml, you now need to make sure some variables are set correctly (see [solr wiki for help](https://wiki.apache.org/solr/SolrTomcat#Configuring_Solr_Home_with_JNDI)):

1. Context: docBase should be set to "/var/solr/solr.war"
2. Environment: name should be set to "solr/home", value="var/solr"

Now you have done all of this, restart tomcat7 and it should all be working!

    sudo service tomcat7 restart

You should now have the solr configs set up. You now need to configure the vhosts if you are planning on doing this.