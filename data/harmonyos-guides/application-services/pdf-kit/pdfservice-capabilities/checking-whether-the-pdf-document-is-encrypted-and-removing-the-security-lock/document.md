# Checking Whether the PDF Document Is Encrypted and Removing the Security Lock

PDF Kit can check whether a PDF document is encrypted and remove the PDF security lock.

Currently, PDF Kit does not support PDF document encryption.

#### API Description

| 
API Name

 | 

Description

 |
| :-- | :-- |
| 

[isEncrypted](https://developer.huawei.com/consumer/en/doc/harmonyos-references/pdf-arkts-pdfservice#section8613112012)(path: string): boolean

 | 

Checks whether the current document is encrypted.

 |
| 

[removeSecurity](https://developer.huawei.com/consumer/en/doc/harmonyos-references/pdf-arkts-pdfservice#section0716101115205)(): boolean

 | 

Removes document security lock.

 |

#### Sample Code

1.  Call the **isEncrypted** method to check whether the PDF document is encrypted.
2.  If the PDF document is encrypted, call the **removeSecurity** method to remove the security lock of the PDF document.

import { pdfService } from '@kit.PDFKit';
import { hilog } from '@kit.PerformanceAnalysisKit';

@Entry
@Component
struct PdfPage {
  private pdfDocument: pdfService.PdfDocument = new pdfService.PdfDocument();
  private context = this.getUIContext().getHostContext() as Context;

  build() {
    Column() {
      // Check whether the document is encrypted and remove the security lock.
      Button('isEncryptedAndRemoveSecurity').onClick(async () => {
        // Ensure that the **input.pdf** document exists in the sandbox directory.
        let filePath = this.context.filesDir + '/input.pdf';
        let isEncrypt = this.pdfDocument.isEncrypted(filePath);
        if (isEncrypt) {
          let hasRemoveEncrypt = this.pdfDocument.removeSecurity();
          hilog.info(0x0000, 'PdfPage', 'isEncryptedAndRemoveSecurity %{public}s!',
            hasRemoveEncrypt ? 'success' : 'fail');
        }
      })
    }
  }
}
