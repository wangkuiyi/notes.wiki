The following C program shows how to allocate and free memory with MKL.

```c
#include <mkl.h>

int main(void) {
    int my_cbwr_branch;
    void *darray;
    int darray_size=1000;
    int alignment=64;

    darray = mkl_malloc (sizeof(double)*darray_size, alignment);
    my_cbwr_branch = mkl_cbwr_get_auto_branch();
    if (mkl_cbwr_set(my_cbwr_branch)) {
        printf("Error in setting MKL_CBWR_BRANCH! Aborting…\n");
        return 0;
    }
    mkl_free(darray);
}
```

To build this program using GCC, type the following command, which assumes that MKL is install to `/opt/intel/mkl`.

```bash
gcc a.c -I /opt/intel/mkl/include -L /opt/intel/mkl/lib -lmkl_intel_ilp64 -lmkl_sequential -lmkl_core -lpthread -lm -ldl
```

To know what libraries are required to link, we can use https://software.intel.com/en-us/articles/intel-mkl-link-line-advisor.

The following is a rewrite of the above program in Go.

```go
package main

// #cgo CFLAGS: -I/opt/intel/mkl/include
// #cgo LDFLAGS: -L/opt/intel/mkl/lib -lmkl_intel_ilp64 -lmkl_sequential -lmkl_core -lpthread -lm -ldl
// #include <mkl.h>
import "C"
import (
	"fmt"
)

func main() {
	darray := C.mkl_malloc(2048, 64)

	my_cbwr_branch := C.mkl_cbwr_get_auto_branch()
	r := C.mkl_cbwr_set(my_cbwr_branch)
	if r != 0 {
		fmt.Printf("Error in setting MKL_CBWR_BRANCH! Aborting…\n")
		return
	}
	C.mkl_free(darray)
}
```

To build it, type the following command.

```bash
go build a.go
```

For more about calling C/C++ code from Go, please refer to

- https://github.com/golang/go/wiki/cgo
- https://dave.cheney.net/tag/cgo

https://software.intel.com/en-us/articles/intel-mkl-link-line-advisor
```