# # 號誌semaphore
```
一個同步物件，用於保持在0至指定最大值之間的一個計數值。當執行緒完成一次對該semaphore物件的等待（wait）時，該計數值減一；當執行緒完成一次對semaphore物件的釋放（release）時，計數值加一。當計數值為0，則執行緒等待該semaphore物件不再能成功直至該semaphore物件變成signaled狀態。semaphore物件的計數值大於0，為signaled狀態；計數值等於0，為nonsignaled狀態。
```
## 語法
```
計數號誌具備兩種操作動作，稱為V（signal()）與P（wait()）（即部分參考書常稱的「PV操作」）。V操作會增加訊號標S的數值，P操作會減少它。

運作方式：

初始化，給與它一個非負數的整數值。
執行P（wait()），訊號標S的值將被減少。企圖進入[臨界區段]的行程，需要先執行P（wait()）。當訊號標S減為負值時，行程會被擋住，不能繼續；當訊號標S不為負值時，行程可以獲准進入臨界區段。
執行V（signal()），訊號標S的值會被增加。結束離開[臨界區段]的行程，將會執行V（signal()）。當訊號標S不為負值時，先前被擋住的其他行程，將可獲准進入[臨界區段]。
```


# Data Race Detector
## Introduction
```
Data races are among the most common and hardest to debug types of bugs in concurrent systems. A data race occurs when two goroutines access the same variable concurrently and at least one of the accesses is a write. See the [The Go Memory Model](https://go.dev/ref/mem/) for details.
```
```
func main() {
	c := make(chan bool)
	m := make(map[string]string)
	go func() {
		m["1"] = "a" // First conflicting access.
		c <- true
	}()
	m["2"] = "b" // Second conflicting access.
	<-c
	for k, v := range m {
		fmt.Println(k, v)
	}
}
```
## Usage
```
To help diagnose such bugs, Go includes a built-in data race detector. To use it, add the -race flag to the go command:

$ go test -race mypkg    // to test the package
$ go run -race mysrc.go  // to run the source file
$ go build -race mycmd   // to build the command
$ go install -race mypkg // to install the package

```
## Report Format
```
When the race detector finds a data race in the program, it prints a report. The report contains stack traces for conflicting accesses, as well as stacks where the involved goroutines were created. Here is an example:

WARNING: DATA RACE
Read by goroutine 185:
  net.(*pollServer).AddFD()
      src/net/fd_unix.go:89 +0x398
  net.(*pollServer).WaitWrite()
      src/net/fd_unix.go:247 +0x45
  net.(*netFD).Write()
      src/net/fd_unix.go:540 +0x4d4
  net.(*conn).Write()
      src/net/net.go:129 +0x101
  net.func·060()
      src/net/timeout_test.go:603 +0xaf

Previous write by goroutine 184:
  net.setWriteDeadline()
      src/net/sockopt_posix.go:135 +0xdf
  net.setDeadline()
      src/net/sockopt_posix.go:144 +0x9c
  net.(*conn).SetDeadline()
      src/net/net.go:161 +0xe3
  net.func·061()
      src/net/timeout_test.go:616 +0x3ed

Goroutine 185 (running) created at:
  net.func·061()
      src/net/timeout_test.go:609 +0x288

Goroutine 184 (running) created at:
  net.TestProlongTimeout()
      src/net/timeout_test.go:618 +0x298
  testing.tRunner()
      src/testing/testing.go:301 +0xe8
```
# 阻斷服務攻擊
```
一種[網路攻擊]手法，其目的在於使目標電腦的[網路]或[系統]資源耗盡，使服務暫時中斷或停止，導致其正常使用者無法存取。

當[駭客]使用網路上兩個或以上被攻陷的電腦作為「[殭屍]向特定的目標發動「阻斷服務」式攻擊時，稱為分散式阻斷服務攻擊（distributed denial-of-service attack，簡稱DDoS攻擊）亦稱洪水攻擊。據2014年統計，被確認為大規模DDoS的攻擊已達平均每小時28次。發起者一般針對重要服務和知名網站進行攻擊，如銀行、信用卡支付閘道器、甚至[根域名伺服器]。

DoS也常見於部分[網路遊戲]，被心懷不滿的玩家或是競爭對手廣泛使用。DoS也常被用於抗議，[自由軟體基金會]創辦人[理察·斯托曼]曾表示，DoS是「網路街頭抗議」的一種形式。[[2]]
```



