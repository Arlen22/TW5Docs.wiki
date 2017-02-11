These are just some ideas collected during use that have been helpful for both code organisation and functionality.

It is possible that these will be better served as separate pages, or each tip could have its own example page if it has code with it.

# Select Widget

The select widget is used to select one item from a defined list of items. The list may be static or dynamically generated.

## Put in a blank option at the top of your options

This makes it cleaner, and if you are using a dynamically generated list it helps prevent the select widgets from keeping a no longer valid value

## Use the value=Value in the option tags 

This lets you use the caption (or other human readable field) of a tiddler if you have complex or long titles. This can be combined with 2 nested $view widgets to show the caption field if there is one, otherwise show the title (update this with a link to that tip).

## Use a tiddler with a name starting with `$:/temp/` or `$:/state/` as the state tiddler 

Unless you have a specific reason to do otherwise, using these as state tiddlers can make your wiki cleaner because those tiddler are treated specially and don't trigger the dirty tag in the wiki that indicates that you have unsaved data when they are modified.

example:

    <!-- State tiddler title is prefixed with '$:/temp/' -->
    <$select
        tiddler='$:/temp/SomeTiddler'
    >
        <!-- Blank option is the first value -->
        <option
            value=''
        >
            --
        </option>
        <$list
             filter='[tag[SelectOptions]]'
        >
            <!-- The value=Value parmeter in the option tag lets you have a clean list even when you have long or complex tiddler titles-->
            <option
                value=<<currentTiddler>>
            >
                <!-- Nested view widgets let you use the caption field, but uses the title if there isn't a caption -->
                <$view
                    field='caption'
                >
                    <$view
                        field='title'
                    />
                </$view>
            </option>
        </$list>
    </$select>