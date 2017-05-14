<img src="https://github.com/Nightonke/BoomMenuButton-Images/blob/master/iOS/TableView.gif">

Attentions when you need a BMB in table-view.

<p align="right"><a href="https://github.com/Nightonke/VHBoomMenuButton/wiki/Use-BMB-in-Table-View-(Swift)">Swift</a> | Objective-C</p>

### Use BMB in Table View

To use BMB in table-view, we need to pay attention to the followings. Check the [demo](https://github.com/Nightonke/VHBoomMenuButton/blob/master/VHBoomMenuButtonDemo/TableViewVC.m) for details.

1. Set the BMB's is-in-list attribute by `bmb.isInList = YES;` to remove background of BMB and get ready for some recycler jobs.
2. In `- (UITableViewCell *)tableView:(UITableView *)tableView cellForRowAtIndexPath:(NSIndexPath *)indexPath` method, remove all the builders of BMB and then add builders to it again:

    ```
    - (UITableViewCell *)tableView:(UITableView *)tableView cellForRowAtIndexPath:(NSIndexPath *)indexPath
    {
        
        ...

        cell.bmb.buttonEnum = VHButtonSimpleCircle;
        cell.bmb.piecePlaceEnum = VHPiecePlaceShare;
        cell.bmb.buttonPlaceEnum = VHButtonPlaceSC_9_1;
        cell.bmb.isInList = YES;
        [cell.bmb clearBuilders];
        for (int i = 0; i < cell.bmb.buttonNumber; i++)
        {
            [cell.bmb addBuilder:[BuilderManager simpleCircleButtonBuilder]];
        }
    }
    ```