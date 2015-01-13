To display the core blocks, we have two steps to execute : 

First, we have to decide what size will have each block.
We give each core possible sizes, and explore all possibilities. Total must be minimal, and int.
Order by size.  
Text : {1, 0.75, 0.5}  
Image : {0.5, 0.25}  
Audio : {1, 0.5}  
Video : {1}  
Torrent : {1, 0.5}  
Map : {1}  
Code : {1}  

Secondly, we execute bin packing algorithm.
Example in JS : 
```javascript
Packer = function(w, h) {
  this.root = { x: 0, y: 0, w: w, h: h };
};

Packer.prototype = {

  fit: function(blocks) {
    var n, node, block;
    for (n = 0; n < blocks.length; n++) {
      block = blocks[n];
      if (node = this.findNode(this.root, block.w, block.h))
        block.fit = this.splitNode(node, block.w, block.h);
    }
  },

  findNode: function(root, w, h) {
    if (root.used)
      return this.findNode(root.right, w, h) || this.findNode(root.down, w, h);
    else if ((w <= root.w) && (h <= root.h))
      return root;
    else
      return null;
  },

  splitNode: function(node, w, h) {
    node.used = true;
    node.down  = { x: node.x,     y: node.y + h, w: node.w,     h: node.h - h };
    node.right = { x: node.x + w, y: node.y,     w: node.w - w, h: h          };
    return node;
  }
}
```

In a few words : we try to fill the space with the biggest pieces, then go to the smaller ones until it fits. When no piece fits, we open a new line and start again.