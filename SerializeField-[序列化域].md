unity API: https://docs.unity3d.com/ScriptReference/SerializeField.html

### [序列化]
从维基百科给的定义来说，序列化是指
* 对同步控制而言，表示强制在同一时间内进行单一存取。
* 在数据存储于传送的部分是指，将一个对象存储至一个储存媒介。例如档案或是记忆体缓衡等，或者透过网络传送资料时进行编码的过程，可以是位元祖或是XML等格式。

也就是说，序列化就是将你所要用到的数据（它可以是一个类，或是一个变量），包括他的字段、名称以及状态转化二进制文件。
***

### [反序列化]
反序列化就是序列化的相反过程。

将序列化的结果转换为对象，也就是他原来的样子。

***

### [unity序列化的条件]
脚本字段须同时满足一下条件才会被序列化：
* public类型
* 非static
* 非const
* 非readonly
* 是untiy可序列化的类型

***

### [unity可序列化的类型]
[unity版本:5.4]
* 所有继承自UnityEngint.object的子类(GameObject,Compoent,MonoBehavioour,Texture2，Animation Clip...)
* 所有基本数据类型(int,string,float,bool...)
* 一些untiy内置类型(Vector2,Vector3,Vector4,Quaternion,Matrix4x4,Color,Rect,LayerMask...)
* 可序列化数组(Array...)
* 可序列化列表(List...)
* 枚举(Enum)
* 结构体(Struct)

***

###[序列化作用]
直观地说，Serialize的作用就是将变量显示在inspector视图上。当你在视图上修改变量的值时，Untiy会把这些变化序列化为二进制文件，在游戏运行时反序列化文件，来赋值给相应的对象。

除了inspectpr视图上的数据修改，MonoBehaviour中的instantiate方法也使用了序列化与反序列化。

***
###[untiy关键字]
SerializeField[序列化域]：是用于非public类型，使非public类型也能被序列化。
`````````````````````````````````````````
using UnityEngine;

public class SomePerson : MonoBehaviour {
	//This field gets serialized because it is public.
	public string name = "John";

	//This field does not get serialized because it is private.
	private int age = 40;

	//This field gets serialized even though it is private
	//because it has the SerializeField attribute applied.
	[SerializeField]
	private bool hasHealthPotion = true;

	void Update () {
	}
}
`````````````````````````````````````````
