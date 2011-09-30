Blocks and slots are a concept found in other templating systems.  I think CakePHP could benefit from them, as they solve a few common problems.

### Problems

* Views can only have one layout. Dynamic regions in the layout, like sidebars and navigation have to be cobbled together using elements, and passing element names around.
* There is no existing way to 'extend' a view or a layout, and provide only the parts that are different.  You must either make extensive use of elements, or repeat HTML + view code.
* Using elements can be difficult in CMS style applications, as it requires having additional files on the filesystem.
* `$scripts_for_layout` is a known problem. It doesn't give enough flexibility, and is hard to extend/divide.

### Possible solution

Implement a block/slot system, and view/layout extension.  Having this will fix the issues illustrated above. Blocks/slots would solve the dynamic regions and scripts_for_layout issue.  While view inheritance would be useful in keeping view code DRY.

### Blocks/slots

Blocks/slots allow for the creation of inline sections of content, similar to elements, but without the overhead of opening a new file and creating a new context. Blocks could be implemented as methods on the view class, or via a helper:

	<?php
	// in the view
	$this->start('sidebar');
	echo 'This is the sidebar';
	$this->end();

	// In the parent view/layout
	echo $this->fetch('sidebar');

Blocks could be fetched multiple times, if necessary.  You could also modify/replace blocks:

	<?php
	// in the view
	$this->start('sidebar');
	echo 'This is the sidebar';
	$this->end();

	// append with a capturing block
	$this->append('sidebar');
	echo 'Also in the sidebar';
	$this->end();

	// append with a string 
	$this->append('sidebar', $this->element('some_content'));

	// replace/set (Note this method has overlay with existing View::set())
	$this->assign('sidebar', $this->element('some_content'));

### Template inheritance

Template inheritance would work in tandem with blocks/slots to provide a different approach to extensible views.  By defining only the sections that are unique (the blocks and content) you can keep the common code in a parent template.  This allows for DRY'er view code:

	<?php
	$this->extend('view_page');

	// create a capturing block
	$this->start('sidebar');
	echo 'the sidebar';
	$this->end();

	// set another block
	$this->assign('sub_title', 'The sub title');

	// The rest of the content not in blocks goes into the 'content' block
	echo 'This is some content';
	?>

	// In view_page.ctp
	<h3><?php echo $this->fetch('sub_title'); ?></h3>
	<?php echo $this->fetch('content'); ?>

Some implementation ideas:

* Extended views can be nested to any depth.
* Any view section - Elements, views, layouts can be extended.
* Any un-captured content from the child template is available as the 'content' block.
* Once the extension stack is done for a view, the layout will be rendered. It can be extended as necessary.

### Open issues

* Method names, many of the method names are short, but some are not due to collisions with existing methods.  This could be solvable, by adding a delgate so blocks are supported by `$this->Blocks->start()` etc.
