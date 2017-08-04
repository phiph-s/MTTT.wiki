# MTTT Developer API

## Getting the TTTApi Instance
1. You need a softdepend or depend to MTTT in your plugin.yml   
`depend: [MTTT]`   
`softdepend: [MTTT]`   
2. Get your TTTApi Instance
```java
TTTApi api;

public void onEnable(){
     ...
     if (Bukkit.getPluginManager().isLoaded("MTTT")){
          api = TTTApi.getInstance();
     }
     else{
          //MTTT not loaded/installed
     }
}
```