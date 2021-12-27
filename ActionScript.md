Not to be confused with macromedia's ActionScript. This is a modified version by EA, and is already compiled into byte-code format. The editor converts them to a more human-readable format, but still it is a farcry from the original ActionScript. An example is shown below, notice all keywords are case sensitive, for now, it is recommended that you copy and paste existing code and change their values. See [[list of all action opcodes and keywords]].

```
function SetOpacity(flags:SupressSuper|SupressArguments|SupressThis, regs:2, reg1:opacity, )
	EAPushValueOfVar "box"
	EAPushConstant "_alpha"
	EAPushRegister 1
	EAPushByte 100
	ActionMultiply
	ActionSetMember
	EAPushConstant ""
	EAPushByte 7
	EAPushRegister 1
	EAPushZero
	ActionGreater
	ActionSetProperty
end
function onUnload()
	EAPushConstant "SetOpacity"
	ActionDelete2
	ActionPop
	EAPushConstant "onUnload"
	ActionDelete2
	ActionPop
end
EAPushValueOfVar "initialized"
ActionLogicalNot
ActionLogicalNot
ActionBranchIfTrue label67
EAPushConstant ""
EAPushByte 7
EAPushFalse
ActionSetProperty
EAPushConstant "initialized"
EAPushTrue
ActionSetVariable
EAPushConstant "FSCommand:"
EAPushConstant "OnInitialized"
EAPushThis
EAPushByte 2
EAPushConstant "qualifyName"
ActionCallFunction
ActionStringConcat
EAPushConstant ""
ActionGetURL2
label67:
ActionStop
ActionEnd
```
The following code from above:
```
EAPushConstant "FSCommand:"
EAPushConstant "OnInitialized"
EAPushThis
EAPushByte 2
EAPushConstant "qualifyName"
ActionCallFunction
ActionStringConcat
EAPushConstant ""
ActionGetURL2
```
Can be interpreted into something like:
```as
getURL2("FSCommand:"+qualifyName(this,"OnInitialized"), "")
```