# Creating cells

Create UITableViewCell with xib

```objective-c
#import <TFBasicDescriptedCell.h>`
```
change subclass
 
```objective-c
@interface MyCustomCell : TFBasicDescriptedCell
```
Design your cell in xib. 

## Height
If you want height of cell to be calculated dynamically by autolayout, setup constraints from up to down. Also for support iOS 7, use wherever you can TFExplicitLabel instead of UILabel. It prevents the text size to be calculated wrong on widescreen devices.

<img src="https://github.com/thefuntasty/TFTableDescriptor/blob/master/screenshot2.png" width=300px />

If your cell have static height, implement **+ (NSNumber *)height**
```objective-c
+ (NSNumber *)height {
    return @44.0;
}
```

## Configuration
For configuration with given data implement **-(void)configureWithData:(id)data**
```objective-c
- (void)configureWithData:(id)data {

    if ([data isKindOfClass:[NSString class]]) {
        self.titleLabel.text = data;
    } 
}
```

## Action response
For example: if you have two buttons in your cell, define ENUM for each in the header file. Something like this:
```objective-c
typedef NS_ENUM(NSInteger, MyButtonCellActionType) {
    MyButtonCellActionTypeTriggerButton1,
    MyButtonCellActionTypeTriggerButton2
};
```

and create IBAction method inside .m file and connect it with buttons. In the method verify whether action can be triggered (a form of response is set). Then create TFRowAction and trigger it.
```objective-c
- (IBAction)buttonActions:(id)sender {

    if ([self.rowDescriptor canTriggerAction]) {
        
        if (sender == self.button1) {
            [self.rowDescriptor triggerAction:[TFRowAction actionWithSender:sender actionType:MyButtonCellActionTypeTriggerButton1]];
        } else if (sender == self.button2) {
            [self.rowDescriptor triggerAction:[TFRowAction actionWithSender:sender actionType:MyButtonCellActionTypeTriggerButton2]];
        }
    }
}
```
You can pass some object as sender like cell, button, etc.

Now you can set appropriate actions in you controller.
```objective-c
row = [TFRowDescriptor descriptorWithRowClass:[MyButtonCell class] data:nil tag:nil];
[row setActionBlock:^(TFRowAction *action) {
        
    if (action.actionType == MyButtonCellActionTypeTriggerButton1) {
        [[[UIAlertView alloc] initWithTitle:@"Action block" message:@"This message was triggered by block" delegate:nil cancelButtonTitle:@"Close" otherButtonTitles: nil] show];
     }
}];
```

More about implementing actions can be found in Table description article. 