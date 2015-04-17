# Creating cells

Create UITableViewCell with xib

```objective-c
#import <TFBasicDescriptedCell.h>`
```
change subclass
 
```objective-c
@interface MyCustomCell : TFBasicDescriptedCell
```
Design your cell in xib. If you want height of cell to be calculated dynamically by autolayout, setup constraints from up to down. Also for support iOS 7, use wherever you can TFExplicitLabel instead of UILabel. It prevents the text size to be calculated wrong on widescreen devices.

If your cell have static height, implement **+ (NSNumber *)height**
```objective-c
+ (NSNumber *)height {
    return @44.0;
}
```
For configuration with given data implement **-(void)configureWithData:(id)data**
```objective-c
- (void)configureWithData:(id)data {

    if ([data isKindOfClass:[NSString class]]) {
        self.titleLabel.text = data;
    } 
}
```
