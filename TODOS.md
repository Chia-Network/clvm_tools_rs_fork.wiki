- Add namespaces ala C++

   Allow

   ```
   (namespace FOO
     (defun function-x ...)
     (defconstant A ...)
     )

   And allow at the top level or defun scope.

   (using FOO)
   (using FOO A)
   (using FOO function-x)```
