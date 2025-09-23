# Usage

`import { ICON_NAME } from 'hpe-icons';`

* Importing components:
 
  NOTE: add [babel-plugin-grommet](https://github.com/grommet/babel-plugin-grommet) to your .babelrc to make sure only the icons imported will be included in the final bundle. If you prefer not to use the plugin, import the icon with its full path:

`import ICON_NAME from 'hpe-icons/icons/ICON_NAME';`


## Example

`import { BatteryEmpty } from 'hpe-icons';`

## Icon updates

 HPE Icons has removed all brand glyphs and reduced the number of icons from the grommet icons set.

## Notable changes

The status icon set has been merged into a single 'fill' style set with the following Grommet status icons removed

* StatusCriticalSmall > StatusCritical
* StatusDisabledSmall > StatusDisabled
* StatusGoodSmall > StatusGood
* StatusInfoSmall > StatusInfo
* StatusUnknownSmall > StatusUnknown
* StatusWarningSmall > StatusWarning

* StatusPlaceholderSmall - **Removed**
* StatusPlaceholder - **Removed**

## Migration guidance

| Grommet Icon           | HPE Icon                | Remap            | Removed logo | Removed icon |
| ---------------------- | ----------------------- | ---------------- | ------------ | ------------ |
| Accessibility          | Accessibility           |                  |              |              |
| Achievement            | Achievement             |                  |              |              |
| Action                 |                         | Connect          |              |              |
| Actions                | Actions                 |                  |              |              |
| Ad                     | Ad                      |                  |              |              |
| Add                    | Add                     |                  |              |              |
| AddCircle              |                         | Add              |              |              |
| AdobeCreativeCloud     |                         |                  | Removed logo |              |
| Aed                    | Aed                     |                  |              |              |
| Aggregate              | Aggregate               |                  |              |              |
| Aid                    | Aid                     |                  |              |              |
| AidOption              |                         | Aid              |              |              |
|                        | AIGen                   |                  |              |              |
|                        | AIGenFill               |                  |              |              |
|                        | AISystems               |                  |              |              |
| Alarm                  | Alarm                   |                  |              |              |
| Alert                  | Alert                   |                  |              |              |
| Amazon                 |                         |                  | Removed logo |              |
| Amex                   |                         |                  | Removed logo |              |
| Analytics              | Analytics               |                  |              |              |
| Anchor                 | Anchor                  |                  |              |              |
| Android                |                         |                  | Removed logo |              |
| Announce               | Announce                |                  |              |              |
|                        | App                     |                  |              |              |
| Apple                  |                         |                  | Removed logo |              |
| AppleAppStore          |                         |                  | Removed logo |              |
| AppleMusic             |                         |                  | Removed logo |              |
| ApplePodcasts          |                         |                  | Removed logo |              |
| Apps                   | Apps                    |                  |              |              |
| AppsRounded            |                         | Apps             |              |              |
| Archive                | Archive                 |                  |              |              |
| Archlinux              |                         |                  | Removed logo |              |
| Article                | Article                 |                  |              |              |
| Aruba                  |                         |                  | Removed logo |              |
| Ascend                 | Ascend                  |                  |              |              |
| Ascending              | Ascending               |                  |              |              |
| AssistListening        | AssistListening         |                  |              |              |
| Atm                    | Atm                     |                  |              |              |
| Attachment             | Attachment              |                  |              |              |
| Attraction             | Attraction              |                  |              |              |
| Baby                   | Baby                    |                  |              |              |
| BackTen                | BackTen                 |                  |              |              |
| Bar                    | Bar                     |                  |              |              |
| BarChart               |                         | ChartBar         |              |              |
| Basket                 |                         | Cart             |              |              |
|                        | Battery                 |                  |              |              |
|                        | BatteryEmpty            |                  |              |              |
|                        | BatteryFull             |                  |              |              |
|                        | BatteryLow              |                  |              |              |
| Beacon                 | Beacon                  |                  |              |              |
| Bike                   | Bike                    |                  |              |              |
| Bitcoin                |                         |                  | Removed logo |              |
| BladesHorizontal       | BladesHorizontal        |                  |              |
| BladesVertical         | BladesVertical          |                  |              |              |
| BlockQuote             |                         |                  |              | Removed icon |
| Blog                   | Blog                    |                  |              |              |
| Bluetooth              | Bluetooth               |                  |              |              |
| Bold                   |                         |                  |              | Removed icon |
| Book                   | Book                    |                  |              |              |
| Bookmark               | Bookmark                |                  |              |              |
| BottomCorner           |                         |                  |              | Removed icon |
| Braille                | Braille                 |                  |              |              |
| Briefcase              | Briefcase               |                  |              |              |
| Brush                  | Brush                   |                  |              |              |
| Bucket                 | Bucket                  |                  |              |              |
| Bug                    | Bug                     |                  |              |              |
|                        | Bulb                    |                  |              |              |
| Bundle                 | Bundle                  |                  |              |              |
| Bus                    | Bus                     |                  |              |              |
| BusinessService        | BusinessService         |                  |              |              |
| Cafeteria              | Cafeteria               |                  |              |              |
| Calculator             | Calculator              |                  |              |              |
| Calendar               | Calendar                |                  |              |              |
| Camera                 | Camera                  |                  |              |              |
| Capacity               |                         |                  |              | Removed icon |
| Car                    | Car                     |                  |              |              |
| CaretDown              | CaretDown               |                  |              |              |
| CaretDownFill          |                         | CaretDown        |              |              |
|                        | CaretLeft               |                  |              |              |
| CaretLeftFill          |                         | CaretLeft        |              |              |
| CaretNext              |                         | CaretRight       |              |              |
| CaretPrevious          |                         | CaretLeft        |              |              |
|                        | CaretRight              |                  |              |              |
| CaretRightFill         |                         | CaretRight       |              |              |
| CaretUp                | CaretUp                 |                  |              |              |
| CaretUpFill            |                         | CaretUp          |              |              |
| Cart                   | Cart                    |                  |              |              |
| Catalog                | Catalog                 |                  |              |              |
| CatalogOption          |                         | Catalog          |              |              |
| Centos                 |                         |                  | Removed logo |              |
| Certificate            | Certificate             |                  |              |              |
| Channel                | Channel                 |                  |              |              |
| ChapterAdd             | ChapterAdd              |                  |              |              |
| ChapterNext            | ChapterNext             |                  |              |              |
| ChapterPrevious        | ChapterPrevious         |                  |              |              |
|                        | ChartBar                |                  |              |              |
|                        | ChartLine               |                  |              |              |
|                        | ChartPie                |                  |              |              |
| Chat                   | Chat                    |                  |              |              |
|                        | ChatConversation        |                  |              |
| ChatOption             |                         | ChatConversation |              |              |
| Checkbox               |                         |                  |              | Removed icon |
| CheckboxSelected       |                         |                  |              | Removed icon |
| Checkmark              | Checkmark               |                  |              |              |
| Chrome                 |                         |                  | Removed logo |              |
| CircleAlert            |                         | Alert            |              |              |
|                        | CircleEmpty             |                  |              |              |
|                        | CircleFill              |                  |              |              |
| CircleInformation      |                         | Info             |              |              |
| CirclePlay             |                         | Play             |              |              |
| CircleQuestion         |                         | Help             |              |              |
| Clear                  | Clear                   |                  |              |              |
| ClearOption            |                         | Erase            |              |              |
| Cli                    |                         | Console          |              |              |
| Clipboard              | Clipboard               |                  |              |              |
| Clock                  | Clock                   |                  |              |              |
| Clone                  | Clone                   |                  |              |              |
| Close                  | Close                   |                  |              |              |
| ClosedCaption          | ClosedCaption           |                  |              |              |
| Cloud                  | Cloud                   |                  |              |              |
|                        | CloudAdd                |                  |              |              |
| CloudComputer          | CloudComputer           |                  |              |              |
| CloudDownload          | CloudDownload           |                  |              |              |
| Cloudlinux             |                         |                  | Removed logo |              |
|                        | CloudLocked             |                  |              |              |
|                        | CloudOffline            |                  |              |              |
| CloudSoftware          | CloudSoftware           |                  |              |              |
| CloudUpload            | CloudUpload             |                  |              |              |
| Cluster                | Cluster                 |                  |              |              |
| CoatCheck              | CoatCheck               |                  |              |              |
| Code                   | Code                    |                  |              |              |
| Codepen                |                         |                  | Removed logo |              |
| CodeSandbox            |                         |                  | Removed logo |              |
| Coffee                 | Coffee                  |                  |              |              |
| Columns                | Columns                 |                  |              |              |
| Command                | Command                 |                  |              |              |
| Compare                | Compare                 |                  |              |              |
| Compass                | Compass                 |                  |              |              |
| Compliance             | Compliance              |                  |              |              |
| Configure              | Configure               |                  |              |              |
| Connect                | Connect                 |                  |              |              |
| Connectivity           | Connectivity            |                  |              |              |
| Console                | Console                 |                  |              |              |
| Contact                | Contact                 |                  |              |              |
| ContactInfo            |                         | Contact          |              |              |
| ContextualHelp         |                         | Help             |              |              |
| Contract               | Contract                |                  |              |              |
| Copy                   | Copy                    |                  |              |              |
| Cpu                    | Cpu                     |                  |              |              |
| CreativeCommons        |                         |                  | Removed logo |              |
| CreditCard             | CreditCard              |                  |              |              |
| Css3                   |                         |                  |              | Removed icon |
| Cube                   | Cube                    |                  |              |              |
| Cubes                  | Cubes                   |                  |              |              |
| Currency               | Currency                |                  |              |              |
| Cursor                 | Cursor                  |                  |              |              |
| Cut                    | Cut                     |                  |              |              |
| Cycle                  | Cycle                   |                  |              |              |
| Dashboard              | Dashboard               |                  |              |              |
| Database               | Database                |                  |              |              |
| Debian                 |                         |                  | Removed logo |              |
| Deliver                | Deliver                 |                  |              |              |
| Deploy                 | Deploy                  |                  |              |              |
| Descend                | Descend                 |                  |              |              |
| Descending             | Descending              |                  |              |              |
| Desktop                | Desktop                 |                  |              |              |
| Detach                 | Detach                  |                  |              |              |
| Device                 | Device                  |                  |              |              |
|                        | Dial                    |                  |              |              |
| Diamond                | Diamond                 |                  |              |              |
| Directions             | Directions              |                  |              |              |
| DisabledOutline        |                         | StatusDisabled   |              |              |
| Disc                   | Disc                    |                  |              |              |
| Dislike                | Dislike                 |                  |              |              |
| DislikeFill            | DislikeFill             |                  |              |              |
| Docker                 |                         |                  | Removed logo |              |
| Document               | Document                |                  |              |              |
| DocumentCloud          | DocumentCloud           |                  |              |              |
| DocumentConfig         | DocumentConfig          |                  |              |
| DocumentCsv            | DocumentCsv             |                  |              |              |
| DocumentDownload       | DocumentDownload        |                  |              |
| DocumentExcel          | DocumentExcel           |                  |              |              |
| DocumentImage          | DocumentImage           |                  |              |              |
| DocumentLocked         | DocumentLocked          |                  |              |
| DocumentMissing        | DocumentMissing         |                  |              |
| DocumentNotes          | DocumentNotes           |                  |              |              |
| DocumentOutlook        | DocumentOutlook         |                  |              |
| DocumentPdf            | DocumentPdf             |                  |              |              |
| DocumentPerformance    | DocumentPerformance     |                  |              |
| DocumentPpt            | DocumentPpt             |                  |              |              |
| DocumentRtf            | DocumentRtf             |                  |              |              |
| DocumentSound          | DocumentSound           |                  |              |
| DocumentStore          | DocumentStore           |                  |              |              |
| DocumentTest           | DocumentTest            |                  |              |              |
| DocumentText           | DocumentText            |                  |              |              |
| DocumentThreat         | DocumentThreat          |                  |              |
| DocumentTime           | DocumentTime            |                  |              |              |
| DocumentTransfer       | DocumentTransfer        |                  |              |
| DocumentTxt            | DocumentTxt             |                  |              |              |
| DocumentUpdate         | DocumentUpdate          |                  |              |
| DocumentUpload         | DocumentUpload          |                  |              |
| DocumentUser           | DocumentUser            |                  |              |              |
| DocumentVerified       | DocumentVerified        |                  |              |
| DocumentVideo          | DocumentVideo           |                  |              |              |
|                        | DocumentWarning         |                  |              |
| DocumentWindows        | DocumentWindows         |                  |              |
| DocumentWord           | DocumentWord            |                  |              |              |
| DocumentZip            | DocumentZip             |                  |              |              |
| Domain                 | Domain                  |                  |              |              |
| Dos                    |                         |                  | Removed logo |              |
| Down                   | Down                    |                  |              |              |
| Download               | Download                |                  |              |              |
| DownloadOption         |                         | Download         |              |              |
| Drag                   | Drag                    |                  |              |              |
| Drawer                 |                         | Inbox            |              |              |
| Dribbble               |                         |                  | Removed logo |              |
| DriveCage              | DriveCage               |                  |              |              |
| Dropbox                |                         |                  | Removed logo |              |
| Duplicate              | Duplicate               |                  |              |              |
| Dxc                    |                         |                  | Removed logo |              |
| Ebay                   |                         |                  | Removed logo |              |
| Edge                   |                         |                  | Removed logo |              |
| Edit                   | Edit                    |                  |              |              |
| Eject                  | Eject                   |                  |              |              |
| Elevator               | Elevator                |                  |              |              |
| Emergency              | Emergency               |                  |              |              |
|                        | EmergencyFill           |                  |              |              |
| Emoji                  |                         |                  |              | Removed icon |
| EmptyCircle            |                         | CircleEmpty      |              |              |
| Erase                  | Erase                   |                  |              |              |
| Escalator              | Escalator               |                  |              |              |
| Expand                 | Expand                  |                  |              |              |
| Ezmeral                |                         |                  | Removed logo |              |
| Facebook               |                         |                  | Removed logo |              |
| FacebookOption         |                         |                  | Removed logo |              |
| Fan                    | Fan                     |                  |              |              |
| FanOption              |                         | Fan              |              |              |
| FastForward            | FastForward             |                  |              |              |
| Favorite               | Favorite                |                  |              |              |
| Fedora                 |                         |                  | Removed logo |              |
| Figma                  |                         |                  | Removed logo |              |
| Filter                 | Filter                  |                  |              |              |
| FingerPrint            | FingerPrint             |                  |              |              |
| Fireball               |                         |                  |              | Removed icon |
| Firefox                |                         |                  | Removed logo |              |
| Firewall               | Firewall                |                  |              |              |
|                        | FiveG                   |                  |              |              |
| Flag                   | Flag                    |                  |              |              |
| FlagFill               |                         | Flag             |              |              |
| Flows                  | Flows                   |                  |              |              |
|                        | Focus                   |                  |              |              |
| Folder                 | Folder                  |                  |              |              |
|                        | FolderAdd               |                  |              |              |
| FolderCycle            | FolderCycle             |                  |              |              |
| FolderOpen             | FolderOpen              |                  |              |              |
|                        | FolderSearch            |                  |              |              |
| FormAdd                |                         | Add              |              |              |
| FormAttachment         |                         | Attachment       |              |              |
| FormCalendar           |                         | Calendar         |              |              |
| FormCheckmark          |                         | Checkmark        |              |              |
| FormClock              |                         | Clock            |              |              |
| FormClose              |                         | Close            |              |              |
| FormCut                |                         | Cut              |              |              |
| FormDown               |                         | Down             |              |              |
| FormEdit               |                         | Edit             |              |              |
| FormFilter             |                         | Filter           |              |              |
| FormFolder             |                         | Folder           |              |              |
| FormLocation           |                         | Location         |              |              |
| FormLock               |                         | Lock             |              |              |
| FormNext               |                         | Right            |              |              |
| FormNextLink           |                         | LinkNext         |              |              |
| FormPin                |                         | Pin              |              |              |
| FormPrevious           |                         | Left             |              |              |
| FormPreviousLink       |                         | LinkPrev         |              |              |
| FormRefresh            |                         | Refresh          |              |              |
| FormSchedule           |                         | Calendar         |              |              |
| FormSearch             |                         | Search           |              |              |
| FormSubtract           |                         | Subtract         |              |              |
| FormTrash              |                         | Trash            |              |              |
| FormUp                 |                         | Up               |              |              |
| FormUpload             |                         | Upload           |              |              |
| FormView               |                         | View             |              |              |
| FormViewHide           |                         | Hide             |              |              |
| ForwardTen             | ForwardTen              |                  |              |              |
| Freebsd                |                         |                  | Removed logo |              |
| Gallery                | Gallery                 |                  |              |              |
| Gamepad                | Gamepad                 |                  |              |              |
| Gateway                | Gateway                 |                  |              |              |
| Gatsbyjs               |                         |                  | Removed logo |              |
| Gem                    | Gem                     |                  |              |              |
| GenAI                  |                         | AIGen            |              |              |
| GenAIFill              |                         | AIGenFill        |              |              |
| Gift                   | Gift                    |                  |              |              |
| Github                 |                         |                  | Removed logo |              |
| Globe                  | Globe                   |                  |              |              |
| Golang                 |                         |                  | Removed logo |              |
| Google                 |                         |                  | Removed logo |              |
| GooglePay              |                         |                  | Removed logo |              |
| GooglePlay             |                         |                  | Removed logo |              |
| GooglePlus             |                         |                  | Removed logo |              |
| GoogleWallet           |                         |                  | Removed logo |              |
|                        | Gpu                     |                  |              |              |
| GraphQl                |                         |                  | Removed logo |              |
| Gremlin                |                         |                  |              | Removed icon |
| Grid                   | Grid                    |                  |              |              |
| Grommet                |                         |                  | Removed logo |              |
| Group                  | Group                   |                  |              |              |
| Grow                   | Grow                    |                  |              |              |
| Hadoop                 |                         |                  | Removed logo |              |
| Halt                   | Halt                    |                  |              |              |
| Help                   | Help                    |                  |              |              |
| HelpBook               | HelpBook                |                  |              |              |
| HelpOption             |                         | Help             |              |              |
| Heroku                 |                         |                  | Removed logo |              |
| Hide                   | Hide                    |                  |              |              |
| History                | History                 |                  |              |              |
| Home                   | Home                    |                  |              |              |
| HomeOption             |                         | Home             |              |              |
| HomeRounded            |                         | Home             |              |              |
| Horton                 |                         |                  | Removed logo |              |
| Host                   | Host                    |                  |              |              |
| HostMaintenance        | HostMaintenance         |                  |              |
| Hp                     |                         |                  | Removed logo |              |
| Hpe                    |                         |                  | Removed logo |              |
| HpeLabs                |                         |                  | Removed logo |              |
| Hpi                    |                         |                  | Removed logo |              |
| Html5                  |                         |                  |              | Removed icon |
| IceCream               | IceCream                |                  |              |              |
| Image                  | Image                   |                  |              |              |
| Impact                 | Impact                  |                  |              |              |
| Inbox                  | Inbox                   |                  |              |              |
| Indicator              |                         | Location         |              |              |
| Info                   | Info                    |                  |              |              |
| Inherit                | Inherit                 |                  |              |              |
| InProgress             | InProgress              |                  |              |              |
| Insecure               | Insecure                |                  |              |              |
| Inspect                | Inspect                 |                  |              |              |
| Instagram              |                         |                  | Removed logo |              |
| Install                | Install                 |                  |              |              |
| InstallOption          |                         | Install          |              |              |
| Integration            | Integration             |                  |              |              |
| InternetExplorer       |                         |                  | Removed logo |              |
| Italic                 |                         |                  |              | Removed icon |
| Iteration              | Iteration               |                  |              |              |
| Java                   |                         |                  |              | Removed icon |
| Js                     |                         |                  |              | Removed icon |
| Key                    | Key                     |                  |              |              |
| Keyboard               | Keyboard                |                  |              |              |
| Kubernetes             |                         |                  | Removed logo |              |
| Language               | Language                |                  |              |              |
| Lastfm                 |                         |                  | Removed logo |              |
| Launch                 |                         | Deploy           |              |              |
| Layer                  | Layer                   |                  |              |              |
|                        | Left                    |                  |              |              |
| License                |                         | Certificate      |              |              |
| Like                   | Like                    |                  |              |              |
| LikeFill               | LikeFill                |                  |              |              |
| LineChart              |                         | ChartLine        |              |              |
| Link                   | Link                    |                  |              |              |
| LinkBottom             | LinkBottom              |                  |              |              |
| LinkDown               |                         | LinkBottom       |              |              |
| Linkedin               |                         |                  | Removed logo |              |
| LinkedinOption         |                         |                  | Removed logo |              |
| LinkNext               | LinkNext                |                  |              |              |
|                        | LinkPrev                |                  |              |              |
| LinkPrevious           |                         | LinkPrev         |              |              |
| LinkTop                | LinkTop                 |                  |              |              |
| LinkUp                 |                         | LinkTop          |              |              |
| List                   | List                    |                  |              |              |
|                        | ListOrdered             |                  |              |              |
|                        | ListUnordered           |                  |              |              |
| Local                  | Local                   |                  |              |              |
| Location               | Location                |                  |              |              |
| LocationPin            | LocationPin             |                  |              |              |
| Lock                   | Lock                    |                  |              |              |
|                        | Lodging                 |                  |              |              |
| Login                  | Login                   |                  |              |              |
| Logout                 | Logout                  |                  |              |              |
| Lounge                 | Lounge                  |                  |              |              |
| Magic                  | Magic                   |                  |              |              |
| Mail                   | Mail                    |                  |              |              |
| MailOption             |                         | Mail             |              |              |
| Mandriva               |                         |                  | Removed logo |              |
| Manual                 | Manual                  |                  |              |              |
| Map                    | Map                     |                  |              |              |
|                        | MapAdd                  |                  |              |              |
| MapLocation            |                         | Map              |              |              |
| Mastercard             |                         |                  | Removed logo |              |
| Medium                 |                         |                  | Removed logo |              |
|                        | Meeting                 |                  |              |              |
| Memory                 | Memory                  |                  |              |              |
| Menu                   | Menu                    |                  |              |              |
| Meta                   |                         |                  | Removed logo |              |
| Microfocus             |                         |                  | Removed logo |              |
| Microphone             | Microphone              |                  |              |              |
|                        | Mode                    |                  |              |              |
| Money                  | Money                   |                  |              |              |
| Monitor                | Monitor                 |                  |              |              |
| Monospace              |                         |                  |              | Removed icon |
| Moon                   | Moon                    |                  |              |              |
| More                   | More                    |                  |              |              |
| MoreVertical           | MoreVertical            |                  |              |              |
| Mouse                  | Mouse                   |                  |              |              |
| Multimedia             | Multimedia              |                  |              |              |
| Multiple               | Multiple                |                  |              |              |
| Music                  | Music                   |                  |              |              |
| Mysql                  |                         |                  | Removed logo |              |
| Navigate               | Navigate                |                  |              |              |
| Network                | Network                 |                  |              |              |
| NetworkDrive           | NetworkDrive            |                  |              |              |
|                        | NetworkSwitch           |                  |              |              |
| New                    | New                     |                  |              |              |
| NewWindow              | NewWindow               |                  |              |              |
| Next                   |                         | Right            |              |              |
| Node                   |                         |                  | Removed logo |              |
| Nodes                  | Nodes                   |                  |              |              |
| Norton                 |                         |                  | Removed logo |              |
| Note                   | Note                    |                  |              |              |
| Notes                  | Notes                   |                  |              |              |
| Notification           | Notification            |                  |              |              |
| Npm                    |                         |                  | Removed logo |              |
| ObjectGroup            | ObjectGroup             |                  |              |              |
| ObjectUngroup          | ObjectUngroup           |                  |              |              |
| OfflineStorage         | OfflineStorage          |                  |              |              |
| Onedrive               |                         |                  | Removed logo |              |
| Opera                  |                         |                  | Removed logo |              |
| Optimize               | Optimize                |                  |              |              |
| Oracle                 |                         |                  | Removed logo |              |
| OrderedList            |                         | ListOrdered      |              |              |
| Organization           | Organization            |                  |              |              |
| Overview               | Overview                |                  |              |              |
| Package                | Package                 |                  |              |              |
| Paint                  | Paint                   |                  |              |              |
| Pan                    | Pan                     |                  |              |              |
| Pause                  | Pause                   |                  |              |              |
| PauseFill              | PauseFill               |                  |              |              |
| Paypal                 |                         |                  | Removed logo |              |
| Performance            | Performance             |                  |              |              |
| PersonalComputer       | PersonalComputer        |                  |              |
| Phone                  | Phone                   |                  |              |              |
| PhoneFlip              | PhoneFlip               |                  |              |              |
| PhoneHorizontal        | PhoneHorizontal         |                  |              |              |
| PhoneVertical          | PhoneVertical           |                  |              |              |
| PieChart               |                         | ChartPie         |              |              |
| PiedPiper              |                         |                  | Removed logo |              |
| Pin                    | Pin                     |                  |              |              |
| Pinterest              |                         |                  | Removed logo |              |
| Plan                   |                         | Calendar         |              |              |
| Play                   | Play                    |                  |              |              |
| PlayFill               | PlayFill                |                  |              |              |
| Plug                   |                         | Connect          |              |              |
| Pocket                 |                         |                  | Removed logo |              |
| Power                  | Power                   |                  |              |              |
| PowerCycle             | PowerCycle              |                  |              |              |
| PowerForceShutdown     | PowerForceShutdown      |                  |              |
| PowerReset             | PowerReset              |                  |              |              |
| PowerShutdown          |                         | Power            |              |              |
| Previous               |                         | Left             |              |              |
| Print                  | Print                   |                  |              |              |
| ProductHunt            |                         |                  | Removed logo |              |
|                        | Progress                |                  |              |              |
| Projects               | Projects                |                  |              |              |
| Qr                     | Qr                      |                  |              |              |
| Radial                 |                         | CircleEmpty      |              |              |
| RadialSelected         |                         | CircleFill       |              |              |
| Raspberry              |                         |                  | Removed logo |              |
| Reactjs                |                         |                  | Removed logo |              |
| Reddit                 |                         |                  | Removed logo |              |
| Redhat                 |                         |                  | Removed logo |              |
| Redo                   | Redo                    |                  |              |              |
| Refresh                | Refresh                 |                  |              |              |
| Resources              | Resources               |                  |              |              |
| Restaurant             | Restaurant              |                  |              |              |
| Restroom               | Restroom                |                  |              |              |
| RestroomMen            | RestroomMen             |                  |              |              |
|                        | RestroomUnisex          |                  |              |              |
| RestroomWomen          | RestroomWomen           |                  |              |
| Resume                 | Resume                  |                  |              |              |
| Return                 | Return                  |                  |              |              |
| Revert                 | Revert                  |                  |              |              |
| Rewind                 | Rewind                  |                  |              |              |
|                        | Right                   |                  |              |              |
| Risk                   | Risk                    |                  |              |              |
| Robot                  | Robot                   |                  |              |              |
| RotateLeft             | RotateLeft              |                  |              |              |
| RotateRight            | RotateRight             |                  |              |              |
| Rss                    | Rss                     |                  |              |              |
| Run                    | Run                     |                  |              |              |
| SafariOption           |                         |                  | Removed logo |              |
| SamsungPay             |                         |                  | Removed logo |              |
| Sans                   | Sans                    |                  |              |              |
| Satellite              | Satellite               |                  |              |              |
| Save                   | Save                    |                  |              |              |
| Scan                   | Scan                    |                  |              |              |
| Schedule               |                         | Calendar         |              |              |
| ScheduleNew            |                         |                  |              | Removed icon |
| SchedulePlay           |                         |                  |              | Removed icon |
| Schedules              |                         |                  |              | Removed icon |
| Sco                    |                         |                  | Removed logo |              |
| Scorecard              | Scorecard               |                  |              |              |
| Script                 | Script                  |                  |              |              |
| Sd                     | SD                      |                  |              |              |
| Search                 | Search                  |                  |              |              |
| SearchAdvanced         | SearchAdvanced          |                  |              |
| Secure                 | Secure                  |                  |              |              |
| Select                 | Select                  |                  |              |              |
| Selection              | Selection               |                  |              |              |
| Semantics              | Semantics               |                  |              |              |
| Send                   | Send                    |                  |              |              |
|                        | Sensor                  |                  |              |              |
|                        | SensorLocked            |                  |              |              |
|                        | SensorOff               |                  |              |              |
| Server                 | Server                  |                  |              |              |
| ServerCluster          | ServerCluster           |                  |              |              |
| Servers                | Servers                 |                  |              |              |
| ServicePlay            | ServicePlay             |                  |              |              |
| Services               | Services                |                  |              |              |
|                        | Settings                |                  |              |              |
| SettingsOption         |                         | Settings         |              |              |
| Share                  | Share                   |                  |              |              |
| ShareOption            |                         | Share            |              |              |
| ShareRounded           |                         | Share            |              |              |
| Shield                 | Shield                  |                  |              |              |
|                        | ShieldCheck             |                  |              |              |
|                        | ShieldEmergency         |                  |              |
| ShieldSecurity         | ShieldSecurity          |                  |              |              |
|                        | ShieldUnsecure          |                  |              |              |
| Shift                  | Shift                   |                  |              |              |
| Shop                   | Shop                    |                  |              |              |
| Sidebar                | Sidebar                 |                  |              |              |
| Sign                   | Sign                    |                  |              |              |
| Skype                  |                         |                  | Removed logo |              |
| Slack                  |                         |                  | Removed logo |              |
| Snapchat               |                         |                  | Removed logo |              |
| Solaris                |                         |                  | Removed logo |              |
| Sort                   |                         |                  |              | Removed icon |
| Soundcloud             |                         |                  | Removed logo |              |
| Spa                    | Spa                     |                  |              |              |
| Spectrum               |                         |                  | Removed logo |              |
| Split                  | Split                   |                  |              |              |
| Splits                 | Splits                  |                  |              |              |
| Spotify                |                         |                  | Removed logo |              |
| Square                 |                         |                  | Removed logo |              |
| StackOverflow          |                         |                  | Removed logo |              |
| Stakeholder            | Stakeholder             |                  |              |              |
| Star                   | Star                    | StarFill         |              |              |
|                        | StarFill                |                  |              |              |
| StarHalf               | StarHalf                |                  |              |              |
|                        | StarHalfFill            |                  |              |              |
| StarOutline            |                         | Star             |              |              |
| StatusCritical         | StatusCritical          |                  |              |              |
| StatusCriticalSmall    |                         | StatusCritical   |              |              |
| StatusDisabled         | StatusDisabled          |                  |              |              |
| StatusDisabledSmall    |                         | StatusDisabled   |              |              |
| StatusGood             | StatusGood              |                  |              |              |
| StatusGoodSmall        |                         | StatusGood       |              |              |
| StatusInfo             | StatusInfo              |                  |              |              |
| StatusInfoSmall        |                         | StatusInfo       |              |              |
| StatusPlaceholder      |                         |                  |              | Removed icon |
| StatusPlaceholderSmall |                         |                  |              | Removed icon |
| StatusUnknown          | StatusUnknown           |                  |              |              |
| StatusUnknownSmall     |                         | StatusUnknown    |              |              |
| StatusWarning          | StatusWarning           |                  |              |              |
| StatusWarningSmall     |                         | StatusWarning    |              |              |
| Steps                  | Steps                   |                  |              |              |
| StepsOption            |                         | Steps            |              |              |
| Stop                   | Stop                    |                  |              |              |
| StopFill               | StopFill                |                  |              |              |
| Storage                | Storage                 |                  |              |              |
| StreetView             | StreetView              |                  |              |              |
| StrikeThrough          |                         |                  |              | Removed icon |
| Stripe                 |                         |                  | Removed logo |              |
| Subscript              |                         |                  |              | Removed icon |
| Subtract               | Subtract                |                  |              |              |
| SubtractCircle         |                         | Subtract         |              |              |
| Sun                    | Sun                     |                  |              |              |
| Superscript            |                         |                  |              | Removed icon |
| Support                | Support                 |                  |              |              |
| Suse                   |                         |                  | Removed logo |              |
| Swift                  |                         |                  | Removed logo |              |
| Swim                   | Swim                    |                  |              |              |
| Switch                 | Switch                  |                  |              |              |
| Sync                   | Sync                    |                  |              |              |
| System                 | System                  |                  |              |              |
| Table                  | Table                   |                  |              |              |
| TableAdd               | TableAdd                |                  |              |              |
|                        | TableAddColumn          |                  |              |
|                        | TableSearch             |                  |              |              |
| Tag                    | Tag                     |                  |              |              |
| Tape                   | Tape                    |                  |              |              |
| TapeOption             |                         | Tape             |              |              |
| Target                 | Target                  |                  |              |              |
| Task                   | Task                    |                  |              |              |
| Tasks                  |                         | Progress         |              |              |
| Technology             | Technology              |                  |              |              |
|                        | Temperature             |                  |              |              |
| Template               | Template                |                  |              |              |
| Terminal               |                         | Console          |              |              |
| Test                   | Test                    |                  |              |              |
| TestDesktop            | TestDesktop             |                  |              |              |
| TextAlignCenter        |                         |                  |              | Removed icon |
| TextAlignFull          |                         |                  |              | Removed icon |
| TextAlignLeft          |                         |                  |              | Removed icon |
| TextAlignRight         |                         |                  |              | Removed icon |
| TextWrap               | TextWrap                |                  |              |              |
|                        | Theme                   |                  |              |              |
| Threads                |                         |                  | Removed logo |              |
| Threats                | Threats                 |                  |              |              |
| ThreeD                 | ThreeD                  |                  |              |              |
| ThreeDffects           | ThreeDffects            |                  |              |              |
| Ticket                 | Ticket                  |                  |              |              |
| Tiktok                 |                         |                  | Removed logo |              |
| Time                   | Time                    |                  |              |              |
| Tip                    |                         | ToolTip          |              |              |
| Toast                  |                         |                  |              | Removed icon |
| Tools                  | Tools                   |                  |              |              |
| Tooltip                | Tooltip                 |                  |              |              |
| TopCorner              |                         |                  |              | Removed icon |
| Train                  | Train                   |                  |              |              |
| Transaction            | Transaction             |                  |              |              |
| Trash                  | Trash                   |                  |              |              |
| Tree                   | Tree                    | TreeNode         |              |              |
|                        | TreeNode                |                  |              |              |
| TreeOption             |                         | Tree             |              |              |
| Trigger                | Trigger                 |                  |              |              |
| Trophy                 | Trophy                  |                  |              |              |
| Troubleshoot           |                         | Tools            |              |              |
| Tty                    | Tty                     |                  |              |              |
| Tumblr                 |                         |                  | Removed logo |              |
| Turbolinux             |                         |                  | Removed logo |              |
| Twitch                 |                         |                  | Removed logo |              |
| Twitter                |                         |                  | Removed logo |              |
| Ubuntu                 |                         |                  | Removed logo |              |
| Underline              |                         |                  |              | Removed icon |
| Undo                   | Undo                    |                  |              |              |
| Unlink                 | Unlink                  |                  |              |              |
| Unlock                 | Unlock                  |                  |              |              |
| UnorderedList          |                         | ListUnordered    |              |              |
| Unsorted               | Unsorted                |                  |              |              |
| Up                     | Up                      |                  |              |              |
| Update                 | Update                  |                  |              |              |
| Upgrade                | Upgrade                 |                  |              |              |
| Upload                 | Upload                  |                  |              |              |
| UploadOption           |                         | Upload           |              |              |
| UsbKey                 | UsbKey                  |                  |              |              |
| User                   | User                    |                  |              |              |
| UserAdd                | UserAdd                 |                  |              |              |
| UserAdmin              | UserAdmin               |                  |              |              |
| UserExpert             | UserExpert              |                  |              |              |
| UserFemale             | UserFemale              |                  |              |              |
| UserManager            | UserManager             |                  |              |              |
| UserNew                | UserNew                 |                  |              |              |
| UserPolice             | UserPolice              |                  |              |              |
| UserSettings           | UserSettings            |                  |              |              |
| UserWorker             | UserWorker              |                  |              |              |
| Validate               | Validate                |                  |              |              |
| Vend                   | Vend                    |                  |              |              |
| Venmo                  |                         |                  | Removed logo |              |
| Video                  | Video                   |                  |              |              |
| View                   | View                    |                  |              |              |
| Vimeo                  |                         |                  | Removed logo |              |
| VirtualMachine         | VirtualMachine          |                  |              |              |
| VirtualStorage         | VirtualStorage          |                  |              |              |
| Visa                   |                         |                  | Removed logo |              |
| VmMaintenance          | VMMaintenance           |                  |              |              |
| Vmware                 |                         |                  | Removed logo |              |
| Volume                 | Volume                  |                  |              |              |
| VolumeControl          |                         | Dial             |              |              |
| VolumeLow              | VolumeLow               |                  |              |              |
| VolumeMute             | VolumeMute              |                  |              |              |
| Vulnerability          | Vulnerability           |                  |              |              |
| Waypoint               | Waypoint                |                  |              |              |
| Webcam                 | Webcam                  |                  |              |              |
| WeChat                 |                         |                  | Removed logo |              |
| WhatsApp               |                         |                  | Removed logo |              |
| Wheelchair             | Wheelchair              |                  |              |              |
| WheelchairActive       | WheelchairActive        |                  |              |
| Wifi                   | Wifi                    |                  |              |              |
|                        | WifiLocked              |                  |              |              |
| WifiLow                | WifiLow                 |                  |              |              |
| WifiMedium             | WifiMedium              |                  |              |              |
| WifiNone               | WifiNone                |                  |              |              |
|                        | WifiOff                 |                  |              |              |
| Windows                |                         |                  | Removed logo |              |
| WindowsLegacy          |                         |                  | Removed logo |              |
| Wordpress              |                         |                  | Removed logo |              |
| Workshop               | Workshop                |                  |              |              |
| X                      |                         |                  | Removed logo |              |
| Xing                   |                         |                  | Removed logo |              |
| Yoga                   | Yoga                    |                  |              |              |
| Youtube                |                         |                  | Removed logo |              |
| Zoom                   |                         |                  | Removed logo |              |
| ZoomIn                 | ZoomIn                  |                  |              |              |
| ZoomOut                | ZoomOut                 |                  |              |              |
