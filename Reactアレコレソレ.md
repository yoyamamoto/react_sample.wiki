## 基本
```
class Form extends React.Component{

  constructor(props){
    super(props);
    // コンポーネントに値を持たせる
    this.state = {
      value : '',
      message : ''
    }
  }

  handleInput ({ target : { value } }) {
    console.log( "onChange");
    this.setState({
      value
    });
  }

  send () {
    console.log( "send" + this.state.value );
    const { value } = this.state;
    this.setState({
      value : '',
      message : value
    })
  }
  
  render () {
    return (
      <div className="Form">
          <input type="text" value={this.state.value} onChange={this.handleInput.bind(this)} />
          <button onClick={this.send.bind(this)}>{this.props.label}</button>
      </div>
    );
  }
}

ReactDOM.render(
  <Form label="send" />,
  document.getElementById('root')
);
```

## 色々
- jsxの場合。{}内がjavascriptを記述できる。

## ライフサイクルまとめ
- https://qiita.com/kawachi/items/092bfc281f88e3a6e456
- https://qiita.com/yukika/items/1859743921a10d7e3e6b
- React Component ライフサイクル ひとめぐり (CodeSandbox...
https://iktakahiro.hatenablog.com/entry/2018/05/28/123000
- https://sbfl.net/blog/2019/02/09/react-hooks-usestate/

