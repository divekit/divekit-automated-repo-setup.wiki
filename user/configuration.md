# Configuration

Before you can configure this tool you have to copy all the relevant example config files inside the *resources/examples/config* folder to the *resources/config* folder in order to create your own config files. If you want to change the standard behaviour you can configure this tool by editing the configs. 

The Divekit uses two types of configs, technical configs and domain specific configs. The contents of technical configs often change each time repositories are generated using the Divekit. Therefore these type of configs are located in the *resources/config* folder of the Divekit. Domain configs do not change each time new repositories are generated because they depend on the type of exercise and the corresponding domain. As a result these configs should be contained in the Origin Project (they dont have to). In the following the different configs, their purpose and their type are listed:

| Config | Purpose | Type |
| --- | --- | --- |
| repositoryConfig | Configure the process of repository generation | Technical Config |
| originRepositoryConfig | Configure solution deletion and variable warnings | Domain Config |
| variationsConfig | Configure different types of variations | Domain Config |
| variableExtensionsConfig | Configure different extensions which are used to generate derivated variables | Domain Config |
| relationsConfig | Configure properties of relations which are used to generate relation variables | Domain Config |