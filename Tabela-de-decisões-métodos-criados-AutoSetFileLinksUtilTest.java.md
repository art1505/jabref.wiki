| Line | Condição | Situação para True | Situação para False |
|---|---|---|---|
| 60 | quando (databaseContext . getFileDirectories (isNotNull ())) | quando (databaseContext . getFileDirectories (isNotNull ())) | when(databaseContext.getFileDirectories(any())) |
| 76 | when(fileDirPrefs.shouldStoreFilesRelativeToBib()).thenReturn(true) | when(fileDirPrefs.shouldStoreFilesRelativeToBib()).thenReturn(true) | when(fileDirPrefs.shouldStoreFilesRelativeToBib()).thenReturn(false) |
