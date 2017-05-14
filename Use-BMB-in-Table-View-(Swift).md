<img src="https://github.com/Nightonke/BoomMenuButton-Images/blob/master/iOS/TableView.gif">

Attentions when you need a BMB in table-view.

<p align="right">Swift | <a href="https://github.com/Nightonke/VHBoomMenuButton/wiki/Use-BMB-in-Table-View-(Objective-C)">Objective-C</a></p>

### Use BMB in Table View

To use BMB in table-view, we need to pay attention to the followings. Check the [demo](https://github.com/Nightonke/VHBoomMenuButton/blob/master/VHBoomMenuButtonSwiftDemo/TableViewVC.swift) for details.

1. Set the BMB's is-in-list attribute by `bmb.isInList = true` to remove background of BMB and get ready for some recycler jobs.
2. In `tableView(_ tableView: UITableView, cellForRowAt indexPath: IndexPath) -> UITableViewCell` method, remove all the builders of BMB and then add builders to it again:

    ```
    func tableView(_ tableView: UITableView, cellForRowAt indexPath: IndexPath) -> UITableViewCell {
        
        ...

        cell.bmb.buttonEnum = .simpleCircle
        cell.bmb.piecePlaceEnum = .share
        cell.bmb.buttonPlaceEnum = .sc_9_1
        cell.bmb.isInList = true
        cell.bmb.clearBuilders()
        for _ in 0..<cell.bmb.buttonPlaceEnum.buttonNumber() {
            cell.bmb.addBuilder(BuilderManager.simpleCircleButtonBuilder())
        }
    }
    ```