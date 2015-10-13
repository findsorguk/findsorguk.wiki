The system relies on Solr for the search indexes and for the fast and efficient running. To get this working, you will need to have Solr installed on your box. The easiest way to do this, is via the deployment of a .war file off a tomcat7 installation ([follow these instructions to install Tomcat](https://www.digitalocean.com/community/tutorials/how-to-install-apache-tomcat-7-on-ubuntu-14-04-via-apt-get)). We use Solr 4.2 which can be downloaded from the [archives ](https://archive.apache.org/dist/lucene/solr/4.2.0/), uncompress you folder of choice and then look for the war file. You will need this in a minute. 

Once you have Tomcat installed, go to your tomcat application manager page. Once there look for the section labelled war file to deploy. Click choose file and find your downloaded war file. Once found click deploy. You should now have solr installed on your box. You now need to get the solr config files into your system.

    sudo mkdir /var/solr/
    cd /var/solr/
    sudo git clone https://github.com/findsorguk/findsorguk-solr.git findsorguk
    sudo mv solr.xml oldSolr.xml
    sudo cp findsorguk/solr.xml.template  findsorguk/solr.xml
    sudo chown -R tomcat7:tomcat7 findsorguk

You should now have the solr configs set up. You now need to configure the vhosts if you are planning on doing this.