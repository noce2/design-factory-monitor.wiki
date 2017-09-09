# Lazy Loading of Insight360 Module
All that was necessary to do this was: 
1. Addition of the angular2-router-loader to the webpack common config
2. Removal of the route path in the feature's routing module, so it became just ''
3. Addition of the route path to app root routing module, using the loadchildren property and specifying the module as the entry point
4. Removal of any typescript imports and angular imports in the app root module

see the feature branch: feature/lazy-loaded-insight360