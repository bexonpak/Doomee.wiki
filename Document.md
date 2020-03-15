## How to Use
Use Doomee to download the files is every simply—often in one line of code!

``` java
Doomee.load("output/", new String[]{"https://www.baidu.com/img/bd_logo1.png"}).start();
```

If you want to use specify the number of simultaneous downloads. you can add `.tasks()` function before `.start()`. The default values is 3.

``` java
Doomee.load("output/", url[]).tasks(5).start();
```

## Using Doomee in terminal
Of course, Doomee can also be used in the terminal.

```
java -jar Doomee.jar -o="output/" -u="https://www.baidu.com/img/bd_logo1.png"
```

For more information please check out in `-h`.

```
java -jar Doomee.jar -h
```
