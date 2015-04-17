# Describing a table
Let's assume that we created cells MyButtonCell (cell with two buttons), MyCustomCell (cell with one label) and MyHeaderView (also cell with one label). Create UIViewController, add UITableView a link to IBOutlet property. Add `#import <TFTableDescriptor/TFTableDescriptor.h>` header. In viewDid you should carry out following things:
* Register cells
* Create table descriptor
* Create sections and rows

## Register cells
Just import headers
```objective-c
#import "MyButtonCell.h"
#import "MyCustomCell.h"
#import "MyHeaderView.h"
```
and register them with macros (let's assume that self.tableView is our UITableView property)
```objective-c
REGISTER_CELL_FOR_TABLE(MyButtonCell, self.tableView);
REGISTER_CELL_FOR_TABLE(MyCustomCell, self.tableView);
REGISTER_HEADER_FOOTER_FOR_TABLE(MyHeaderView, self.tableView);
```
We are ready to use our cells

## Create table descriptor
Create property in our controller
```objective-c
@property (nonatomic, strong) TFTableDescriptor *tableDescriptor;
```
and create variable in viewDidLoad after Registrations and pass tableView as parameter
```objective-c
TFTableDescriptor *table = [TFTableDescriptor descriptorWithTable:self.tableView];
```
this will set tableView's delegate and datasource to table descriptor.
## Add rows and cells

```objective-c
TFSectionDescriptor *section;
TFRowDescriptor *row;

section = [TFSectionDescriptor descriptorWithTag:TableSectionTagButtons title:@"Section with buttons"];
section.sectionClass = [MyHeaderView class];
row = [TFRowDescriptor descriptorWithRowClass:[MyCustomCell class] data:@"Add row at bottom" tag:kRowTagAddToBottom];
[section addRow:row];
[table addSection:section];

// At last, save reference
self.tableDescriptor = table;
```
You can pass tags to sections and row for future recognition. Section tags are NSInteger type. Row tags are NSString type. 

```objective-c
TFRowDescriptor *row = [self.tableDescriptor rowForTag:kRowTagAddToBottom];
MyCustomCell *cell = (MyCustomCell *)[self.tableDescriptor cellForRow:row];
```

# Manipulating with table
## Selecting cells

You can access selected cell's descriptor by *TFTableDescriptor* delegate method. If you want to access its cell, use tableDescriptor's cellForRow: method.

```objective-c
- (void)tableDescriptor:(TFTableDescriptor *)descriptor didSelectRow:(TFRowDescriptor *)rowDescriptor {
    UITableViewCell *cell = [self.tableDescriptor cellForRow:rowDescriptor];
}
```

## Inserting and removing cells

You can also insert or remove cell from table according to its tag or row descriptor.

```objective-c
[self.tableDescriptor insertRow:[TFRowDescriptor descriptorWithRowClass:[MyCustomCell class] data:@"IN FRONT OF CELL"] inFrontOfRow:inFrontOfRow rowAnimation:UITableViewRowAnimationLeft];

[self.tableDescriptor removeRow:row rowAnimation:UITableViewRowAnimationRight];
```

There are methods for inserting cells at top, bottom and after or in front of specific row. Animation type can be changed by rowAnimation parameter.

## Responding to actions
Each row can be setup to response to action. There are two ways
* Blocks
* Target-selector

### Blocks
Cell should define actionType by ENUM (see Creating cell article for more details).
```objective-c
row = [TFRowDescriptor descriptorWithRowClass:[MyButtonCell class] data:nil tag:nil];
[row setActionBlock:^(TFRowAction *action) {
        
    if (action.actionType == MyButtonCellActionTypeTriggerButton1) {
        [[[UIAlertView alloc] initWithTitle:@"Action block" message:@"This message was triggered by block" delegate:nil cancelButtonTitle:@"Close" otherButtonTitles: nil] show];
    } 
    // by action.sender can be passed some object, like cell or button
}];
```

### Selectors
Create a method in your controller
```objective-c
- (void)cellActionTrigger:(TFRowAction *)action {
    if (action.actionType == MyButtonCellActionTypeTriggerButton2) {

        [[[UIAlertView alloc] initWithTitle:@"Action selector" message:@"This message was triggered by selector" delegate:nil cancelButtonTitle:@"Close" otherButtonTitles: nil] show];

    }
}
```
and set target-action for row
```objective-c
[row setTarget:self withSelector:@selector(cellActionTrigger:)];
```
