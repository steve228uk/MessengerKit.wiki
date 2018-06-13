At the core of MessengerKit is `MSGMessengerViewController`. This should be subclassed within your app and used as the base for your app's messenger.

Let's take a quick look at the most basic usage of `MSGMessengerViewController`

```swift
import UIKit
import MessengerKit

class ViewController: MSGMessengerViewController {

    
    // Users in the chat
    
    let steve = User(displayName: "Steve", avatar: #imageLiteral(resourceName: "steve228uk"), avatarUrl: nil, isSender: true)
    
    let tim = User(displayName: "Tim", avatar: #imageLiteral(resourceName: "timi"), avatarUrl: nil, isSender: false)
    
    // Messages
    
    lazy var messages: [[MSGMessage]] = {
        return [
            [
                MSGMessage(id: 1, body: .emoji("🐙💦🔫"), user: tim, sentAt: Date()),
            ],
            [
                MSGMessage(id: 2, body: .text("Yeah sure, gimme 5"), user: steve, sentAt: Date()),
                MSGMessage(id: 3, body: .text("Okay ready when you are"), user: steve, sentAt: Date())
            ]
        ]
    }()
    
    // Lifecycle
    
    override func viewDidLoad() {
        super.viewDidLoad()
        dataSource = self
    }

}

// MARK: - MSGDataSource

extension ViewController: MSGDataSource {
    
    func numberOfSections() -> Int {
        return messages.count
    }
    
    func numberOfMessages(in section: Int) -> Int {
        return messages[section].count
    }
    
    func message(for indexPath: IndexPath) -> MSGMessage {
        return messages[indexPath.section][indexPath.item]
    }
    
    func footerTitle(for section: Int) -> String? {
        return "Just now"
    }
    
    func headerTitle(for section: Int) -> String? {
        return messages[section].first?.user.displayName
    }

}
```

This will produce a messenger that looks something like this:

<img src="https://github.com/steve228uk/MessengerKit/blob/master/readme-resources/screenshots/default.png" alt="Default MSGMessengerViewController" style="max-height: 150px">


> If you haven't already, check out the [example project](https://github.com/steve228uk/MessengerKit/tree/master/Messenger) that demonstates the default usage of MessengerKit.