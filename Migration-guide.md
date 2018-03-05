## Migrating from hapi-sequelize to hapi-sequelizejs
1. Uninstall hapi-sequelize:

`npm uninstall --save hapi-sequelize`

2. Install hapi-sequelizejs:

`npm install --save hapi-sequelizejs`

3. Update your `server.register` to require the new package:
```javascript
server.register([
  {
      register: require('hapi-sequelizejs'),
      options: [...]
  }
]);
```

4. Update your controllers to use the correct plugin name to get the DB instance:
```javascript
request.server.plugins['hapi-sequelizejs']
```
