# How do I obtain the used cache size of an application and clear the cache?

**Answer**

You can use [storageStatistics.getCurrentBundleStats](https://developer.huawei.com/consumer/en/doc/harmonyos-references/js-apis-file-storage-statistics#storagestatisticsgetcurrentbundlestats9) to obtain the used cache size of an application. To clear the cache, call **cacheDir** of the context to obtain the cache directory, call the [@ohos.file.fs](https://developer.huawei.com/consumer/en/doc/harmonyos-references/js-apis-file-fs) API to determine whether the directory is a file or folder, and then clear the cache.

If you want to clear the cache of the application, you need to use the following code to clear the cache of each module-level and application-level context.

**Sample Code**

import { fileIo, storageStatistics } from '@kit.CoreFileKit';
import { BusinessError } from '@kit.BasicServicesKit';

@Entry
@Component
struct ClearCache {
  // Create a file in the cache
  writeFile() {
    let filePath = this.getUIContext().getHostContext()!.cacheDir + '/test.txt';
    let fileStream = fileIo.createStreamSync(filePath, 'w+');
    fileStream.writeSync('1145141919810');
    fileStream.close();
  }

  // Obtain the size of the application data space
  getCache() {
    storageStatistics.getCurrentBundleStats((error: BusinessError, bundleStats: storageStatistics.BundleStats) => {
      if (error) {
        console.error('getCurrentBundleStats failed with error:' + JSON.stringify(error));
      } else {
        console.info('getCurrentBundleStats successfully:' + JSON.stringify(bundleStats));
        console.info('appsize :' + bundleStats.appSize);
        console.info('cacheSize :' + bundleStats.cacheSize);
        console.info('dataSize :' + bundleStats.dataSize);
      }
    });
  }

  // Clear cache
  clearCache() {
    let cacheDir = this.getUIContext().getHostContext()!.cacheDir;
    console.info(cacheDir);

    fileIo.listFile(cacheDir).then((filenames) => {
      for (let i = 0; i < filenames.length; i++) {
        let dirPath = cacheDir + '/' + filenames\[i\];
        console.log(dirPath);
        // Determine whether it is a folder
        let isDirectory: boolean = false;
        try {
          isDirectory = fileIo.statSync(dirPath).isDirectory();
        } catch (e) {
          console.error(JSON.stringify(e));
        }

        if (isDirectory) {
          fileIo.rmdirSync(dirPath);
        } else {
          fileIo.unlink(dirPath).then(() => {
            console.info('remove file succeed');
          }).catch((err: Error) => {
            console.error('remove file failed with error message: ' + err.message);
          });
        }
      }

    })
  }

  build() {
    Column() {
      Button('Write data to cache')
        .onClick(() => {
          this.writeFile();
        })
      Button('Get the system cache size')
        .onClick(() => {
          this.getCache();
        })
      Button('Click to clear cache')
        .onClick(() => {
          this.clearCache();
        })
    }
  }
}
