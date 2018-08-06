Stack is a FIFO struct.<br>
You can do it in rjs like this:
`
var Stack = NewStack("Your Stack Name");
if !Stack{
      output("ERROR DATA");
      exit(0);
}
Stack.Push("lol");
output(Stack.Pop());    //lol

`