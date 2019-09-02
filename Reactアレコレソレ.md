Welcome to the react_sample wiki!

```
class Rect extends React.Component {
  constructor (props) {
    super(props)
    // コンポーネントの状態を内部に持つ
    constructor(props){
        super(props);
        this.state = {
        value : '',
        message : ''
        }

    }
  }
  
  InputFunc ({ target : { value } }) {
    // setter hoge
    this.setState({
      value
    });
  }

}
```