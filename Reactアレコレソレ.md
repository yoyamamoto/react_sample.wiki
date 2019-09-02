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