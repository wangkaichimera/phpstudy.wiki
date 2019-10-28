# PHP版本之间不兼容导致的问题：
2019-10-28 第一次提交1，2
2019-10-28 第二次提交3，4（待整理确认）
## 1.Array 数组元素的引用
自 PHP 5.4 起可以用直接对函数或方法调用的结果进行数组解引用，在此之前只能通过一个临时变量。
自 PHP 5.5 起可以直接对一个数组原型进行数组解引用。

    function getArray() {
        return array(1, 2, 3);
    }

    // on PHP 5.4
    $secondElement = getArray()[1];

    // previously
    $tmp = getArray();
    $secondElement = $tmp[1];

    // or
    list(, $secondElement) = getArray();

https://www.php.net/manual/zh/language.types.array.php

## 2.empty()函数的参数
在 PHP 5.5 之前，empty() 仅支持变量；任何其他东西将会导致一个解析错误。换言之，下列代码不会生效： empty(trim($name))。 作为替代，应该使用trim($name) == false.

https://www.php.net/manual/zh/function.empty.php

## 3.PHP-5.3向更高版本迁移之不兼容

原文链接：https://segmentfault.com/a/1190000000353091
![](https://github.com/wangkaichimera/phpstudy/blob/master/img/screenshot-segmentfault.com-2019.10.28-10-56-47.png)

## 4.PHP5.0~5.6 各版本兼容性cURL文件上传功能实例分析

原文链接：https://www.jb51.net/article/139950.htm
![](https://github.com/wangkaichimera/phpstudy/blob/master/img/screenshot-www.jb51.net-2019.10.28-10-57-31.png)
