# BrowsableEndpoint

The `org.apache.camel.spi.BrowsableEndpoint` is an extension interface an `Endpoint` may implement to support the browsing of the Message [Exchanges](exchange.md) which are pending or have been sent on it.

Some implementations include:

-   [ActiveMQ](../components/4.22.x/activemq-component.md) for queues only
    
-   [Browse](../components/4.22.x/browse-component.md)
    
-   [File](../components/4.22.x/file-component.md) and [FTP](../components/4.22.x/ftp-component.md)
    
-   [JMS](../components/4.22.x/jms-component.md) for queues only
    
-   [Mock](../components/4.22.x/mock-component.md)
    
-   [SEDA](../components/4.22.x/seda-component.md)