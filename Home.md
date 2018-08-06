Welcome to the BLACKcc wiki!
JavaScript的组成

ECMAScript	(核心)：规定了JS的语法和基本对象。

DOM	文档对象模型：处理网页内容的方法和接口标记型文档。HTML

BOM	浏览器对象模型：与浏览器交互的方法和接口



注：外部引用时script标签内不能有script代码，即使写了也不会执行。 





JavaScript语法及规则



基本数据类型

类似于java中的基本数据类型

string                 字符串类型。””和’’都是字符串。 JavaScript中没有单个字符

boolean             布尔类型。  固定值为true和false

number             数字类型。  任意数字

null                     空，一个占位符。

undefined    未定义类型，该类型只有一个固定值即undefined，表示变量声明却未定义具体的值。

 

注：因为undefined是从null中派生出来的，所以undefined==null



JavaScript区别于java，是弱类型语言，变量的使用不用严格遵循规范，所以一个变量声明好之后，是可以赋予任意类型的值。 



通过typeof运算符可以分辨变量值属于哪种基本数据类型 (对变量或值调用typeof运算符将返回数据类型),ECMAScript实现之初的一个bug，null属于基本数据类型，typeof(null)-->object



引用数据类型

引用类型通常叫做类（class），但在JavaScript中，因为不存在编译过程，所以没有类的概念，所处理的引用数据类型都是对象。

标准创建方式：

	var str = new String();//和java相同

	var str = new String;  //js独有的方式



正则对象

egExp对象的创建方式

var reg = new RegExp("表达式");            （开发中基本不用）

var reg = /^表达式$/;                                直接量（开发中常用）

直接量中存在边界，即^代表开始，$代表结束

直接量方式的正则是对象，不是字符串，别用引号

test方法

正则对象.test(string);		用来校验字符串是否匹配正则。

						全部字符匹配返回true；有字符不匹配返回false



正则对象使用注意事项

/^表达式$/	    只要有无法成立正则的字符存在，即为false。

全部符合为true

（检查严格，眼睛不揉沙子）

适用于表单校验

/表达式/        只要有成立正则的字符存在，即为true。

全部不符合为false

（检查不严格，懒人思想）

				适用于字符串查找、替换



JS数组的特性

JS数组可以看做 Java中的ArrayList 集合。

数组中的每一个成员没有类型限制，及可以存放任意类型

数组的长度可以自动修改 

JS数组的四种创建方式

1> var arr = [1,2,3,”a”,true]; //常用的JS数组。 长度5

2>var arr = new Array();创建一个数组对象，数组长度默认为0

3>var arr = new Array(4);

数组长度是4，相当于开辟了长度为4的空间，每个元素是undefined。（仅在显示数组时进行处理，undefined为了方便显示变成了空字符串形式，其值本质仍然是undefined）

4>var arr = new Array(“a”,”b”,true);  //创建了一个数组，长度3, 	数组元素是”a”,”b”,true



JS数组的常用属性/方法

length()

join():把数组的所有元素放入一个字符串,元素通过指定的分隔符进行分隔.

pop():删除并返回数组的最后一个元素.

push():向数组末尾添加一个或多个元素,并返回新的长度.

reverse():颠倒数组中的元素.

物理翻转:就是把元素的角标进行互换.



全局函数（global）

eval():计算JavaScript字符串,并把它作为脚本代码执行.

作用：用于增强程序的扩展性。

注：只可以传递原始数据类型string，传递String对象无作用。



编码和解码

URL/URI编码：中文及特殊符号   %16进制

作用：保证数据传递的完整性。

encodeURI():把字符串编码为URI

decodeURI():解码某个编码的URI



URI和URL的区别

URI是统一资源标识符。  标识资源详细名称。

URL是统一资源定位器。 定位资源的网络位置。

资源：可以通过浏览器访问的信息统统称为资源。（图片、文本、HTML、CSS等等。。。。）

URI标识资源的详细名称，包含资源名。

URL定位资源的网络位置。包含http://

例如：

http://www.itcast.cn/                  是URL

/a.html                                                 是URI

http://www.itcast.cn/a.html           既是URL，也是URI



字符串转数字

parseInt(string);               string按照字面值转换为整数类型，小数点后面部分不关注。

parseFloat(string);           string按照字面值转换为小数类型。 

注：

如果字符串的某个字符从字面值上无法转为数字，那么从该字符开始停止转换，仅返回前面正确的转换值。（例如：11.5a55，parseInt结果11，parseFloat结果11.5）

 如果字符串的第一个字符就无法从字面值上转为数字，那么停止转换，返回NaN

NaN（Not A Number，一个数字类型的标识，表示不是一个正确的数字）

函数使用的注意事项

JavaScript函数调用执行完毕一定有返回值，值及类型根据return决定，如果未return具体值，返回值为undefined；

JavaScript函数若同名，则不存在方法重载，只有方法相互覆盖，最后定义的函数覆盖之前的定义；

因为JavaScript不存在函数重载，所以JavaScript仅根据方法名来调用函数，即使实参与函数的形参不匹配，也不会影响正常调用；

如果形参未赋值，就使用默认值undefined

自定义对象

无形参格式：

function 对象名(){

	函数体

}

带参数格式：

function 对象名(参数列表){

	函数体

}



有属性格式：

function 对象名(){

		this.属性名1=属性值1;

		this.属性名2=属性值2;

		…….

}

this表示当前对象。

示例1：（this表示的是Person对象）



对象直接量

开发中可以用一种简单的方式直接创建自定义的JavaScript对象，这种方式称为“对象直接量”。

格式：

         var 对象名 = {属性名1:”属性值1”, 属性名2:”属性值2”, 属性名3:”属性值3”……};

注：该方式直接创建出实例对象，无需构建函数，无需再**new创建实例对象，直接使用即可**



BOM对象

BOM对象是什么？有什么用？

BOM（Browser Object Model）浏览器对象模型

浏览器：IE、火狐、谷歌等

作用：用来执行浏览器的相关操作。（例如：浏览器的地址、弹出消息等）

  一般情况下，window代表了BOM对象。

  window对象是JavaScript的内置对象，使用window对象调用方法时可以省略window不写。



消息框

alert()

confirm():确认框，用于告知用户信息并收集用户的选择

该方法有返回值，用户通过选择“确定”或者“取消”，方法结束会返回boolean类型的值。

“确定”返回ture；

“取消”返回false；



定时器 (比较杂,没整理好)

setInterval方法在创建一个定时器的同时，还会返回一个的定时器的ID，该ID就代表这个定时器。

此定时器ID在当前页面是不重复的。

我们可以通过clearInterval方法，指定某个循环定时器 停止 

格式：

         clearInterval(定时器ID);



一次性定时器，调用一次就会创建并执行一个定时器一次。

格式：

         setTimeout(调用方法,毫秒值);



我们可以通过clearTimeout方法，指定某个一次性定时器 停止

格式：

	clearTimeout (定时器ID);



location对象

location 对象包含浏览器 地址栏 的信息。

设置href属性，浏览器就会跳转到对应的路径



DOM对象

DOM对象是什么？有什么作用？

DOM（Document Object Model） 文档对象模型

 文档：标记型文档（HTML等）

DOM是将标记型文档中所有内容（标签、文本、属性）都封装成对象，

通过操作对象的属性或者方法，来达到操作或者改变HTML展示效果的目的。



DOM树

上述HTML文档会被浏览器 由上到下依次 加载并解析。

加载到浏览器的内存

加载并解析到内存中，会生成一张DOM树



OM树，是一个文档节点对象，即DOM对象。

	一个HTML文档加载到内存中就会形成一个DOM对象

DOM树的特点：

	必定会有一个根节点

	每个节点都是节点对象

	常见的节点关系：父子节点关系

	文本节点对象没有子节点---叶子节点

	每个节点都有一个父节点，零到多个子节点

	只有根节点没有父节点



获取元素对象的四种方式

在JavaScript中，我们可以通过DOM对象的4种方式获取对应的元素对象：

l  getElementById();   ---通过元素ID获取对应元素对象

可以通过ID获取对应的元素对象，如果找不到，返回null

 

l  getElementsByName();   ---通过元素的name属性获取符合要求的所有元素

l  getElementsByTagName();   ---通过元素的元素名属性获取符合要求的所有元素

l  getElementsByClassName();   ---通过元素的class属性获取符合要求的所有元素

可以获取到元素节点对象 数组；如果找不到，返回 空数组

 

注：获取某个/某些元素节点对象，必须保证元素节点对象被先加载到内存中![三笠酱](http://image.so.com/v?q=%E8%BF%9B%E5%87%BB%E7%9A%84%E5%B7%A8%E4%BA%BA&src=tab_www&correct=%E8%BF%9B%E5%87%BB%E7%9A%84%E5%B7%A8%E4%BA%BA&cmsid=651a8d41238f139218a6bfc173b55c37&cmran=0&cmras=6&cn=0&gn=0&kn=50#multiple=0&gsrc=1&dataindex=35&id=6e3d6216d0487a4d961fa2d4f8cc2cd3&currsn=0&jdx=35&fsn=110)



元素对象常见属性

value 

className:

元素对象.className， 获取元素对象的class属性值。

元素对象. className =属性值     设置元素对象的class属性值。

修改元素样式



checked

元素对象.checked， 获取元素对象的checked属性值。

元素对象. checked =属性值     设置元素对象的checked属性值。

注：HTML中checked=”checked”，JavaScript中返回true，false

修改单选/复选的 选中与否



innerHTML

元素对象.innerHTML，  获取元素对象的内容体

元素对象.innerHTML=值     设置元素对象的内容体

操作元素的内容体



常见的JS事件

onclick

焦点事件（onblur、onfoucs） 

域内容改变事件（onchange）： 元素组件的值发生改变时触发 

加载完毕事件（onload）：元素组件加载完毕时触发。

表单提交事件（onsubmit）：表单的提交按钮被点击时触发

例:onsubmit="return  run1()"

注意：该事件需要返回boolean类型的值来执行 提交/阻止 表单数据的操作。

事件得到true，提交表单数据

事件得到false，阻止表单数据提交



键位弹起事件（onkeyup）:在组件中输入某些内容时，键盘键位弹起时触发该事件

鼠标移入事件（onmouseover）：鼠标移入某个元素组件时触发

鼠标移出事件（onmouseout）：鼠标移出某元素时触发



JS事件的两种绑定方式

元素事件句柄绑定:将事件以元素属性的方式写到标签内部，进而绑定对应函数。

1.为事件绑定一个无参函数

示例2：为事件绑定一个有参函数 

示例3：为事件绑定一个有参函数-this

示例4：为事件绑定多个函数

事件句柄绑定方式-

		优点：①开发快捷

		      ②传参方便

		      ③可以绑定多个函数

		缺点：JS和HTML代码高度糅合在一起，不利于多部门的项目开发维护

DOM绑定方式:使用DOM的属性方式绑定事件。 

DOM绑定方式-

			优点：使得HTML代码和JS代码完全分离

			缺点：①不能传递参数。    解决：匿名函数是可以的

				  ②一个事件只能绑定一个函数    解决：匿名函数内部是可以绑定多个哈数。
