# 前置依赖
* 空数组、null、undefined均视为空字符串。
* vd被添加至真实dom后，遍历检测所有空字符串，为其创建内容为空的TextNode，保证节点对应（vd对应一个Dom，连续的text对应一个TextNode）。

# 基础部分
> 没有增删，只有更改的diff。

节点自身有2种状态：Text和Dom，变化引申出4种状态T2T、D2D、D2T、T2D。\
状态机只看当前（之前结束后）状态，并根据自身变化决定下一状态，因此此时有16种（4*4）状态，之前的4种和本身4种。\
`first`指vd的第一个孩子节点，`index`指vd的索引，`start`指真实Dom索引。

#### TT2TT
* 第一个T为first，记录record的index为0，start为0。
* 检查两个T2T内容是否变化，如是，记录刚才的record，进行textContent更新。

#### TT2TD
* 第一个T为first，记录record的index为0，start为0。
* 检查第一个T2T内容是否变化，如是，记录刚才的record，进行textContent更新。
* 第二个T2D由于之前为T2T状态，之前的Text内容可能发生变更，记录刚才的record，进行textContent更新。
* 处理T2D，start++为1，插入Dom，start++为2（为方便逻辑处理，start始终停留在Text上，遇到Dom跳到其之后）。

# 扩展部分
> 没有更改，只有增删。

# 高级部分
> 增删改混合的情况。