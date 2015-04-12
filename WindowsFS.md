# Windows File System

  * [ReactOS Doxygen](http://www.reactos.org/generated/doxygen/) is a great source of information on Windows kernel. We can't use hidden Windows structures or call non-exported functions, but we can learn how the kernel works (ex. looking at IoCreateStreamFileObject to understand why an IRP\_MJ\_CLEANUP is fired).
  * An OSR [article](http://www.osronline.com/article.cfm?article=280) on file system structures debugging.

### Symbolic Links

  * Symbolic Links http://msdn2.microsoft.com/en-us/library/aa365680.aspx
  * Symbolic Link Effects on File Systems Functions http://msdn2.microsoft.com/en-us/library/aa365682.aspx
  * Programming Considerations http://msdn2.microsoft.com/en-us/library/aa365460.aspx
    * Symbolic links are reparse points

### Softwares

  * [Ladislav Zezula](http://www.zezula.net/) wrote two great softwares ([Filespy](http://www.zezula.net/en/fstools/filespy.html) and [FileTest](http://www.zezula.net/en/fstools/filetest.html)) for filesystem testing
  * [Filemon](http://www.microsoft.com/technet/sysinternals/utilities/filemon.mspx) monitors file operations
