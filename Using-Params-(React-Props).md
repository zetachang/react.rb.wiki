In React.js components may be passed "props" when the enclosing component is rendered.  The same is true in Reactive-Record, but we use the term params (following Rails terminology.)  

In React.js you access the props via the special variable `props` which returns an js object, likewise in Reactive Ruby you use the params method which returns a hash of the passed params.

Like React.js you can declare which params you expect, but in Reactive Ruby you get many additional benefits to doing this.

* Params can optionally be typed, and will be type checked.
* Params automatically get accessor and update methods declared.
* Reactive Ruby will perform automatic type conversion from json values back to the correct type.
* Reactive Ruby handles Proc type params specially making upwards, and two communication easy.

Lets compare some more JS to Ruby

```javascript
var Comment = React.createClass({
  render: function() {
    return (
      <div className="comment">
        <h2 className="commentAuthor">
          {this.props.author}
        </h2>
        this.props.comment
      </div>
    );
  }
});

var CommentList = React.createClass({
  render: function() {
    return (
      <div className="commentList">
        <Comment author="Pete Hunt" comment="This is one comment"/>
        <Comment author="Jordan Walke" comment="This is *another* comment" />
      </div>
    );
  }
});
```
Ruby
```ruby
class Comment 
  include React::Component
  define_state :author, type: String
  define_state :comment, type: String
  def render
    div.comment do
      h2.commentAuthor {author} # you could access author as params[:author]
      comment                   # you could access comment as params[:comment]
    end
  end
end

class CommentList
  include React::Component
  def render 
    div.commentList do
      Comment(author: "Pete Hunt", comment: "This is a comment")
      Comment(author: "Jordan Walke", comment: "This is *another* comment")
    end
  end
end
```