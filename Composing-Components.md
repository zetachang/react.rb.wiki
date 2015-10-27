Reactive Ruby composes components just like React.js...

```javascript
var CommentList = React.createClass({
  render: function() {
    return (
      <div className="commentList">
        Hello, world! I am a CommentList.
      </div>
    );
  }
});

var CommentForm = React.createClass({
  render: function() {
    return (
      <div className="commentForm">
        Hello, world! I am a CommentForm.
      </div>
    );
  }
});

var CommentBox = React.createClass({
  render: function() {
    return (
      <div className="commentBox">
        <h1>Comments</h1>
        <CommentList />
        <CommentForm />
      </div>
    );
  }
});
```
```ruby
class CommentList
  include React::Component
  def render
    div.comment_list { "hello, world! I am CommentList" }   # comment_list will be translated to comment-list
  end
end

class CommentForm
  include React::Component
  def render
    div.comment_form { "Hello, world! I am a CommentForm" } # comment_form will be translated to comment-form
  end
end

class CommentBox
  include React::Component
  def render 
    div.comment_box do
      h1 { "Comments " }
      CommentList {}  # components rendered using their class names
      CommentForm {} 
    end
  end
end
```