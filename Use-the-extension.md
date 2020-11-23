⚠️ Make sure the configuration is properly installed before proceeding further ( see the [Intallation page](https://github.com/Makunda/Demeter/wiki/Install-the-extension) for more information )

## Configure the output directory
To generate reports and get the statistics from your applications, you need to configure the directory where they will be exported. The path has to point on a valid and created directory ( Make sure you have access to this folder).    
In the Cypher console type :  
```python
CALL demeter.set.outputDirectory("C:/Users/VALID_PATH/")
```

## Extract statistics & generate report for your application
The Demeter extension allows you to quicly generate a report and get your applications insights.  
>    @param ConfigurationName Name of the configuration ( by default, the name of the configuration is "Configuration_1" )
>    @param ApplicationName Name of the application to process
```python
CALL demeter.statistics.highlights(String ConfigurationName, String ApplicationName);
```  
Usage example :  
```python
CALL demeter.statistics.highlights("Configuration_1", "Hades");
```  

## Apply tags on your application

## Clean the procedures tags 

## Alterate the knowledge base & choose what to tag 

## Save the actual state of the knowledge base

## Remove the knowledge base 
:warning: Remove the knowledge base from your system will 