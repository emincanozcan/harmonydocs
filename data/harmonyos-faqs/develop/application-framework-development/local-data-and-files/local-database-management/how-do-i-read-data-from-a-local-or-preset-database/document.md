# How do I read data from a local or preset database?

**Solution**

1.  Use the APIs of Core File Kit to open the local database, read data, and write the data to the database file in the application's sandbox directory **/data/app/el2/100/database/(_bundleName_)/entry/rdb/**.
    
    import { fileIo } from '@kit.CoreFileKit';
    import { relationalStore } from '@kit.ArkData';
    import { common } from '@kit.AbilityKit';
    import { BusinessError } from '@kit.BasicServicesKit';
    
    // Obtaining the Context in EntryAbility, save it to AppStorage, then use AppStorage to retrieve it in the utility class.
    let context = AppStorage.get('context') as UIContext;
    let UiAbilityContent = context.getHostContext() as common.UIAbilityContext;
    let RDBDirectory = UiAbilityContent.databaseDir;
    let resource = UiAbilityContent.resourceManager;
    
    function initDatabase() {
      // Create a database sandbox directory
      try {
        let dirPath = RDBDirectory + '/entry';
        fileIo.mkdirSync(dirPath);
        dirPath = dirPath + '/rdb';
        fileIo.mkdirSync(dirPath);
      } catch (error) {
        console.error(\`mkdir rdbPath failed, error code: ${error.code}, message: ${error.message}.\`);
      }
    
      // Set db name
      let dbName: string = 'Objective.db';
    
      // Read the db file in the rawfile directory
      try {
        let content = resource.getRawFileContentSync(dbName);
        let cFile = RDBDirectory + '/entry/rdb/' + dbName;
        let cacheFile = fileIo.openSync(cFile, fileIo.OpenMode.READ\_WRITE | fileIo.OpenMode.CREATE);
        fileIo.write(cacheFile.fd, content.buffer);
        fileIo.closeSync(cacheFile.fd);
      } catch (error) {
        console.error(\`callback getRawFd failed, error code: ${error.code}, message: ${error.message}.\`);
      }
    }
    
2.  Use [getRdbStore](https://developer.huawei.com/consumer/en/doc/harmonyos-references/arkts-apis-data-relationalstore-f#relationalstoregetrdbstore) to obtain the .db file stored in the sandbox directory.
    
    async function getRDB(): Promise<relationalStore.RdbStore | undefined> {
      let result: relationalStore.RdbStore | undefined = undefined;
      const STORE\_CONFIG: relationalStore.StoreConfig = {
        name: 'Objective.db',
        securityLevel: relationalStore.SecurityLevel.S1
      };
    
      await relationalStore.getRdbStore(UiAbilityContent, STORE\_CONFIG).then((rdbStore: relationalStore.RdbStore) => {
        result = rdbStore;
        console.info('Get RdbStore successfully.');
      }).catch((err: BusinessError) => {
        console.error(\`Get RdbStore failed, code is ${err.code}, message is ${err.message}\`);
      });
      return result;
    }
