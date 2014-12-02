GOSS has several configuration files that it needs to deal with in order to operate effectively.  In the karaf osgi environment these configuration files should be placed in $KARAF_HOME/etc.  

Mandatory configuration files:
* pnnl.goss.core.cfg
* pnnl.goss.core.client.cfg

If you are using LDAP login:
* LDAPLogin.xml

If you are using one of the different broker configuration files we provide:
* pnnl-goss-activemq-broker.xml
* pnnl-goss-activemq-broker-nosecurity.xml
* pnnl.goss.activemq.server-default.cfg
