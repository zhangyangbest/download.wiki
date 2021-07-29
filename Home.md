Welcome to the download wiki!
```// package main


// import "fmt"
// func main() {
// 	fmt.Println("ddddddddddddd")
// 	defer func () {
// 		recover()
// 	}()
// 	// recover()
// 	panic("dxddd")
// 	fmt.Println("xxxxxxxxxxxxxxxxxx")

// }



package main
import (
	"fmt"
	"runtime"
	"math/rand"
	"time"
)
// func main(){
	// fmt.Println("sssssssssssssssssssssssssssssss")
    // // ch:=make(chan int) //这里就是创建了一个channel，这是无缓冲管道注意
    // // go func(){                  //创建子go程
    // //     // for i:=0;i<6;i++{
    // //     //     num:=<-ch     //循环写入管道
    // //     //     fmt.Println("读出",num)
    // //     // }
	// // 	fmt.Println("sub goroutine")
	// // 	//写入
	// // 	<-ch
    // // }()

    // // // for i:=0;i<6;i++{      //主go程
    // // //     ch<- i       //循环读出管道
    // // //     fmt.Println("写入",i)
    // // // }
	// // fmt.Println("go goroutine")
	// // ch<-1
	// defer func() {
	// 	err := recover()
	// 	fmt.Println("eeeeeeeeeeeeeeeee:", err)
	// }()
	// fmt.Println("111111111111111111111")

	// chanInt := make(chan int)
 	
	// go func() {
	// 	chanInt <- 1
	// 	chanInt <- 2
	// 	defer close(chanInt)
	// }()
	// fmt.Println("xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx")
	// for {
	// 	res, ok := <-chanInt
	// 	if !ok {
	// 		break
	// 	}
	// 	fmt.Println(res)
	// }
	// fmt.Println("endendendendendendendendendendendendendendendendend")
	// defer func() {
	// 	if err:=recover(); err!=nil {
	// 		fmt.Println("ererrrrr", err)
	// 	}
	// }()

	// for i:=0;i<5;i++ {
	// 	go func() {
	// 	defer func() {
	// 		if err:=recover(); err!=nil {
	// 			fmt.Println("ererrrrr", err)
	// 		}
	// 	}()

	// 	panic("ddddddd")
	// }()
	// 	panic("ddddddddddddddddddd")
	// }
	
	// time.Sleep(30*time.Second)
	// fmt.Println("lllllllllll")


	
// }

func main() {
    // for i := 0; i < 4; i++ {
    //     queryAll()
    //     fmt.Printf("goroutines: %d\n", runtime.NumGoroutine())
    // }
	defer func() {
        fmt.Println("goroutines: ", runtime.NumGoroutine())
    }()

    var ch chan struct{}
    go func() {
        ch <- struct{}{}
    }()
    
    time.Sleep(time.Second)
}

func queryAll() int {
    ch := make(chan int)
    for i := 0; i < 3; i++ {
        go func() { ch <- query() }()
     }
    return <-ch
}

func query() int {
    n := rand.Intn(100)
    time.Sleep(time.Duration(n) * time.Millisecond)
    return n
}
```