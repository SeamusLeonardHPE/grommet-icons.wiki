# 🧭 Icon Library Migration Guide
**From:** `Grommet Icons (Legacy)`  
**To:** `HPE Design System Icons`

---

## Overview
This migration introduces an updated icon library with improved naming consistency, clearer semantics, and refined visual alignment.  
Some icons remain unchanged, others are deprecated, and several have been remapped to new names for consistency.

---

## 1. Migration Summary

| Category | Description | Action Required |
|---------------|--------------|-----------------|
| ✅ **No change** | Icon name and purpose are identical between libraries. | Repoint library — existing imports will continue to work. |
| ⚠️ **Deprecated** | Icon is removed with no direct replacement. | Review each use; replace with a suitable semantic or visual alternative where appropriate. Request help from the DS team if no candidate is found. |
| 🔁 **Remapped** | Icon name or glyph meaning has changed. | Update import paths and component references according to the mapping table provided. |
| 🌟 **New** | Icon is a new addtion to the set. | No migration steps required. |
---

## 2. How to Migrate in Code

If your project imports icons as React components (for example, from a shared package), update your imports to match the new library.

**Library example:**

    // Before
    import { Alert } from 'grommet-icons';

    // After
    import { Alert } from 'HPE-icons';


**Renamed Example:**

    // Before
    import { StatusCriticalSmall  } from 'grommet-icons';

    // After
    import { StatusCritical } from 'HPE-icons';

### Tips
- Deprecated icons will no longer resolve — remove or replace before upgrading.
- Run a build or TypeScript check to catch unresolved imports.
- If you use automated visual regression (e.g., Storybook with Chromatic or Loki), trigger a full re-snapshot after migration.
- For design QA, verify all icon components still match their intended semantic meaning and scale (typically 24 px).

---

## 3. Mapping Reference

| Legacy Name            | New Name            | Status                | Remap Name       |
| ---------------------- | ------------------- | --------------------- | ---------------- |
| Accessibility          | Accessibility       | ✅ Unchanged           |                  |
| Achievement            | Achievement         | ✅ Unchanged           |                  |
| Action                 |                     | 🔁 Remapped           | Connect          |
| Actions                | Actions             | ✅ Unchanged           |                  |
| Ad                     | Ad                  | ✅ Unchanged           |                  |
| Add                    | Add                 | ✅ Unchanged           |                  |
| AddCircle              |                     | 🔁 Remapped           | Add              |
| AdobeCreativeCloud     |                     | ⚠️ Deprecated - Logo  |                  |
| Aed                    | Aed                 | ✅ Unchanged           |                  |
| Aggregate              | Aggregate           | ✅ Unchanged           |                  |
| Aid                    | Aid                 | ✅ Unchanged           |                  |
| AidOption              |                     | 🔁 Remapped           | Aid              |
|                        | AIGen               | 🌟 New                |                  |
|                        | AIGenFill           | 🌟 New                |                  |
|                        | AISystems           | 🌟 New                |                  |
| Alarm                  | Alarm               | ✅ Unchanged           |                  |
| Alert                  | Alert               | ✅ Unchanged           |                  |
| Amazon                 |                     | ⚠️ Deprecated - Logo  |                  |
| Amex                   |                     | ⚠️ Deprecated - Logo  |                  |
| Analytics              | Analytics           | ✅ Unchanged           |                  |
| Anchor                 | Anchor              | ✅ Unchanged           |                  |
| Android                |                     | ⚠️ Deprecated - Logo  |                  |
| Announce               | Announce            | ✅ Unchanged           |                  |
|                        | App                 | 🌟 New                |                  |
| Apple                  |                     | ⚠️ Deprecated - Logo  |                  |
| AppleAppStore          |                     | ⚠️ Deprecated - Logo  |                  |
| AppleMusic             |                     | ⚠️ Deprecated - Logo  |                  |
| ApplePodcasts          |                     | ⚠️ Deprecated - Logo  |                  |
| Apps                   | Apps                | ✅ Unchanged           |                  |
| AppsRounded            |                     | 🔁 Remapped           | Apps             |
| Archive                | Archive             | ✅ Unchanged           |                  |
| Archlinux              |                     | ⚠️ Deprecated - Logo  |                  |
| Article                | Article             | ✅ Unchanged           |                  |
| Aruba                  |                     | ⚠️ Deprecated - Logo  |                  |
| Ascend                 | Ascend              | ✅ Unchanged           |                  |
| Ascending              | Ascending           | ✅ Unchanged           |                  |
| AssistListening        | AssistListening     | ✅ Unchanged           |                  |
| Atm                    | Atm                 | ✅ Unchanged           |                  |
| Attachment             | Attachment          | ✅ Unchanged           |                  |
| Attraction             | Attraction          | ✅ Unchanged           |                  |
| Baby                   | Baby                | ✅ Unchanged           |                  |
| BackTen                | BackTen             | ✅ Unchanged           |                  |
| Bar                    | Bar                 | ✅ Unchanged           |                  |
| BarChart               |                     | 🔁 Remapped           | ChartBar         |
| Basket                 |                     | 🔁 Remapped           | Cart             |
|                        | Battery             | 🌟 New                |                  |
|                        | BatteryEmpty        | 🌟 New                |                  |
|                        | BatteryFull         | 🌟 New                |                  |
|                        | BatteryLow          | 🌟 New                |                  |
| Beacon                 | Beacon              | ✅ Unchanged           |                  |
| Bike                   | Bike                | ✅ Unchanged           |                  |
| Bitcoin                |                     | ⚠️ Deprecated - Logo  |                  |
| BladesHorizontal       | BladesHorizontal    | ✅ Unchanged           |                  |
| BladesVertical         | BladesVertical      | ✅ Unchanged           |                  |
| BlockQuote             |                     | ⚠️ Deprecated - Glyph |                  |
| Blog                   | Blog                | ✅ Unchanged           |                  |
| Bluetooth              | Bluetooth           | ✅ Unchanged           |                  |
| Bold                   |                     | ⚠️ Deprecated - Glyph |                  |
| Book                   | Book                | ✅ Unchanged           |                  |
| Bookmark               | Bookmark            | ✅ Unchanged           |                  |
| BottomCorner           |                     | ⚠️ Deprecated - Glyph |                  |
| Braille                | Braille             | ✅ Unchanged           |                  |
| Briefcase              | Briefcase           | ✅ Unchanged           |                  |
| Brush                  | Brush               | ✅ Unchanged           |                  |
| Bucket                 | Bucket              | ✅ Unchanged           |                  |
| Bug                    | Bug                 | ✅ Unchanged           |                  |
|                        | Bulb                | 🌟 New                |                  |
| Bundle                 | Bundle              | ✅ Unchanged           |                  |
| Bus                    | Bus                 | ✅ Unchanged           |                  |
| BusinessService        | BusinessService     | ✅ Unchanged           |                  |
| Cafeteria              | Cafeteria           | ✅ Unchanged           |                  |
| Calculator             | Calculator          | ✅ Unchanged           |                  |
| Calendar               | Calendar            | ✅ Unchanged           |                  |
| Camera                 | Camera              | ✅ Unchanged           |                  |
| Capacity               |                     | ⚠️ Deprecated - Glyph |                  |
| Car                    | Car                 | ✅ Unchanged           |                  |
| CaretDown              | CaretDown           | ✅ Unchanged           |                  |
| CaretDownFill          |                     | 🔁 Remapped           | CaretDown        |
|                        | CaretLeft           | 🌟 New                |                  |
| CaretLeftFill          |                     | 🔁 Remapped           | CaretLeft        |
| CaretNext              |                     | 🔁 Remapped           | CaretRight       |
| CaretPrevious          |                     | 🔁 Remapped           | CaretLeft        |
|                        | CaretRight          | 🌟 New                |                  |
| CaretRightFill         |                     | 🔁 Remapped           | CaretRight       |
| CaretUp                | CaretUp             | ✅ Unchanged           |                  |
| CaretUpFill            |                     | 🔁 Remapped           | CaretUp          |
| Cart                   | Cart                | ✅ Unchanged           |                  |
| Catalog                | Catalog             | ✅ Unchanged           |                  |
| CatalogOption          |                     | 🔁 Remapped           | Catalog          |
| Centos                 |                     | ⚠️ Deprecated - Logo  |                  |
| Certificate            | Certificate         | ✅ Unchanged           |                  |
| Channel                | Channel             | ✅ Unchanged           |                  |
| ChapterAdd             | ChapterAdd          | ✅ Unchanged           |                  |
| ChapterNext            | ChapterNext         | ✅ Unchanged           |                  |
| ChapterPrevious        | ChapterPrevious     | ✅ Unchanged           |                  |
|                        | ChartBar            | 🌟 New                |                  |
|                        | ChartLine           | 🌟 New                |                  |
|                        | ChartPie            | 🌟 New                |                  |
| Chat                   | Chat                | ✅ Unchanged           |                  |
|                        | ChatConversation    | 🌟 New                |                  |
| ChatOption             |                     | 🔁 Remapped           | ChatConversation |
| Checkbox               |                     | ⚠️ Deprecated - Glyph |                  |
| CheckboxSelected       |                     | ⚠️ Deprecated - Glyph |                  |
| Checkmark              | Checkmark           | ✅ Unchanged           |                  |
| Chrome                 |                     | ⚠️ Deprecated - Logo  |                  |
| CircleAlert            |                     | 🔁 Remapped           | Alert            |
|                        | CircleEmpty         | 🌟 New                |                  |
|                        | CircleFill          | 🌟 New                |                  |
| CircleInformation      |                     | 🔁 Remapped           | Info             |
| CirclePlay             |                     | 🔁 Remapped           | Play             |
| CircleQuestion         |                     | 🔁 Remapped           | Help             |
| Clear                  | Clear               | ✅ Unchanged           |                  |
| ClearOption            |                     | 🔁 Remapped           | Erase            |
| Cli                    |                     | 🔁 Remapped           | Console          |
| Clipboard              | Clipboard           | ✅ Unchanged           |                  |
| Clock                  | Clock               | ✅ Unchanged           |                  |
| Clone                  | Clone               | ✅ Unchanged           |                  |
| Close                  | Close               | ✅ Unchanged           |                  |
| ClosedCaption          | ClosedCaption       | ✅ Unchanged           |                  |
| Cloud                  | Cloud               | ✅ Unchanged           |                  |
|                        | CloudAdd            | 🌟 New                |                  |
| CloudComputer          | CloudComputer       | ✅ Unchanged           |                  |
| CloudDownload          | CloudDownload       | ✅ Unchanged           |                  |
| Cloudlinux             |                     | ⚠️ Deprecated - Logo  |                  |
|                        | CloudLocked         | 🌟 New                |                  |
|                        | CloudOffline        | 🌟 New                |                  |
| CloudSoftware          | CloudSoftware       | ✅ Unchanged           |                  |
| CloudUpload            | CloudUpload         | ✅ Unchanged           |                  |
| Cluster                | Cluster             | ✅ Unchanged           |                  |
| CoatCheck              | CoatCheck           | ✅ Unchanged           |                  |
| Code                   | Code                | ✅ Unchanged           |                  |
| Codepen                |                     | ⚠️ Deprecated - Logo  |                  |
| CodeSandbox            |                     | ⚠️ Deprecated - Logo  |                  |
| Coffee                 | Coffee              | ✅ Unchanged           |                  |
| Columns                | Columns             | ✅ Unchanged           |                  |
| Command                | Command             | ✅ Unchanged           |                  |
| Compare                | Compare             | ✅ Unchanged           |                  |
| Compass                | Compass             | ✅ Unchanged           |                  |
| Compliance             | Compliance          | ✅ Unchanged           |                  |
| Configure              | Configure           | ✅ Unchanged           |                  |
| Connect                | Connect             | ✅ Unchanged           |                  |
| Connectivity           | Connectivity        | ✅ Unchanged           |                  |
| Console                | Console             | ✅ Unchanged           |                  |
| Contact                | Contact             | ✅ Unchanged           |                  |
| ContactInfo            |                     | 🔁 Remapped           | Contact          |
| ContextualHelp         |                     | 🔁 Remapped           | Help             |
| Contract               | Contract            | ✅ Unchanged           |                  |
| Copy                   | Copy                | ✅ Unchanged           |                  |
| Cpu                    | Cpu                 | ✅ Unchanged           |                  |
| CreativeCommons        |                     | ⚠️ Deprecated - Logo  |                  |
| CreditCard             | CreditCard          | ✅ Unchanged           |                  |
| Css3                   |                     | ⚠️ Deprecated - Glyph |                  |
| Cube                   | Cube                | ✅ Unchanged           |                  |
| Cubes                  | Cubes               | ✅ Unchanged           |                  |
| Currency               | Currency            | ✅ Unchanged           |                  |
| Cursor                 | Cursor              | ✅ Unchanged           |                  |
| Cut                    | Cut                 | ✅ Unchanged           |                  |
| Cycle                  | Cycle               | ✅ Unchanged           |                  |
| Dashboard              | Dashboard           | ✅ Unchanged           |                  |
| Database               | Database            | ✅ Unchanged           |                  |
| Debian                 |                     | ⚠️ Deprecated - Logo  |                  |
| Deliver                | Deliver             | ✅ Unchanged           |                  |
| Deploy                 | Deploy              | ✅ Unchanged           |                  |
| Descend                | Descend             | ✅ Unchanged           |                  |
| Descending             | Descending          | ✅ Unchanged           |                  |
| Desktop                | Desktop             | ✅ Unchanged           |                  |
| Detach                 | Detach              | ✅ Unchanged           |                  |
| Device                 | Device              | ✅ Unchanged           |                  |
|                        | Dial                | 🌟 New                |                  |
| Diamond                | Diamond             | ✅ Unchanged           |                  |
| Directions             | Directions          | ✅ Unchanged           |                  |
| DisabledOutline        |                     | 🔁 Remapped           | StatusDisabled   |
| Disc                   | Disc                | ✅ Unchanged           |                  |
| Dislike                | Dislike             | ✅ Unchanged           |                  |
| DislikeFill            | DislikeFill         | ✅ Unchanged           |                  |
| Docker                 |                     | ⚠️ Deprecated - Logo  |                  |
| Document               | Document            | ✅ Unchanged           |                  |
| DocumentCloud          | DocumentCloud       | ✅ Unchanged           |                  |
| DocumentConfig         | DocumentConfig      | ✅ Unchanged           |                  |
| DocumentCsv            | DocumentCsv         | ✅ Unchanged           |                  |
| DocumentDownload       | DocumentDownload    | ✅ Unchanged           |                  |
| DocumentExcel          | DocumentExcel       | ✅ Unchanged           |                  |
| DocumentImage          | DocumentImage       | ✅ Unchanged           |                  |
| DocumentLocked         | DocumentLocked      | ✅ Unchanged           |                  |
| DocumentMissing        | DocumentMissing     | ✅ Unchanged           |                  |
| DocumentNotes          | DocumentNotes       | ✅ Unchanged           |                  |
| DocumentOutlook        | DocumentOutlook     | ✅ Unchanged           |                  |
| DocumentPdf            | DocumentPdf         | ✅ Unchanged           |                  |
| DocumentPerformance    | DocumentPerformance | ✅ Unchanged           |                  |
| DocumentPpt            | DocumentPpt         | ✅ Unchanged           |                  |
| DocumentRtf            | DocumentRtf         | ✅ Unchanged           |                  |
| DocumentSound          | DocumentSound       | ✅ Unchanged           |                  |
| DocumentStore          | DocumentStore       | ✅ Unchanged           |                  |
| DocumentTest           | DocumentTest        | ✅ Unchanged           |                  |
| DocumentText           | DocumentText        | ✅ Unchanged           |                  |
| DocumentThreat         | DocumentThreat      | ✅ Unchanged           |                  |
| DocumentTime           | DocumentTime        | ✅ Unchanged           |                  |
| DocumentTransfer       | DocumentTransfer    | ✅ Unchanged           |                  |
| DocumentTxt            | DocumentTxt         | ✅ Unchanged           |                  |
| DocumentUpdate         | DocumentUpdate      | ✅ Unchanged           |                  |
| DocumentUpload         | DocumentUpload      | ✅ Unchanged           |                  |
| DocumentUser           | DocumentUser        | ✅ Unchanged           |                  |
| DocumentVerified       | DocumentVerified    | ✅ Unchanged           |                  |
| DocumentVideo          | DocumentVideo       | ✅ Unchanged           |                  |
|                        | DocumentWarning     | 🌟 New                |                  |
| DocumentWindows        | DocumentWindows     | ✅ Unchanged           |                  |
| DocumentWord           | DocumentWord        | ✅ Unchanged           |                  |
| DocumentZip            | DocumentZip         | ✅ Unchanged           |                  |
| Domain                 | Domain              | ✅ Unchanged           |                  |
| Dos                    |                     | ⚠️ Deprecated - Logo  |                  |
| Down                   | Down                | ✅ Unchanged           |                  |
| Download               | Download            | ✅ Unchanged           |                  |
| DownloadOption         |                     | 🔁 Remapped           | Download         |
| Drag                   | Drag                | ✅ Unchanged           |                  |
| Drawer                 |                     | 🔁 Remapped           | Inbox            |
| Dribbble               |                     | ⚠️ Deprecated - Logo  |                  |
| DriveCage              | DriveCage           | ✅ Unchanged           |                  |
| Dropbox                |                     | ⚠️ Deprecated - Logo  |                  |
| Duplicate              | Duplicate           | ✅ Unchanged           |                  |
| Dxc                    |                     | ⚠️ Deprecated - Logo  |                  |
| Ebay                   |                     | ⚠️ Deprecated - Logo  |                  |
| Edge                   |                     | ⚠️ Deprecated - Logo  |                  |
| Edit                   | Edit                | ✅ Unchanged           |                  |
| Eject                  | Eject               | ✅ Unchanged           |                  |
| Elevator               | Elevator            | ✅ Unchanged           |                  |
| Emergency              | Emergency           | ✅ Unchanged           |                  |
|                        | EmergencyFill       | 🌟 New                |                  |
| Emoji                  |                     | ⚠️ Deprecated - Glyph |                  |
| EmptyCircle            |                     | 🔁 Remapped           | CircleEmpty      |
| Erase                  | Erase               | ✅ Unchanged           |                  |
| Escalator              | Escalator           | ✅ Unchanged           |                  |
| Expand                 | Expand              | ✅ Unchanged           |                  |
| Ezmeral                |                     | ⚠️ Deprecated - Logo  |                  |
| Facebook               |                     | ⚠️ Deprecated - Logo  |                  |
| FacebookOption         |                     | ⚠️ Deprecated - Logo  |                  |
| Fan                    | Fan                 | ✅ Unchanged           |                  |
| FanOption              |                     | 🔁 Remapped           | Fan              |
| FastForward            | FastForward         | ✅ Unchanged           |                  |
| Favorite               | Favorite            | ✅ Unchanged           |                  |
| Fedora                 |                     | ⚠️ Deprecated - Logo  |                  |
| Figma                  |                     | ⚠️ Deprecated - Logo  |                  |
| Filter                 | Filter              | ✅ Unchanged           |                  |
| FingerPrint            | FingerPrint         | ✅ Unchanged           |                  |
| Fireball               |                     | ⚠️ Deprecated - Glyph |                  |
| Firefox                |                     | ⚠️ Deprecated - Logo  |                  |
| Firewall               | Firewall            | ✅ Unchanged           |                  |
|                        | FiveG               | 🌟 New                |                  |
| Flag                   | Flag                | ✅ Unchanged           |                  |
| FlagFill               |                     | 🔁 Remapped           | Flag             |
| Flows                  | Flows               | ✅ Unchanged           |                  |
|                        | Focus               | 🌟 New                |                  |
| Folder                 | Folder              | ✅ Unchanged           |                  |
|                        | FolderAdd           | 🌟 New                |                  |
| FolderCycle            | FolderCycle         | ✅ Unchanged           |                  |
| FolderOpen             | FolderOpen          | ✅ Unchanged           |                  |
|                        | FolderSearch        | 🌟 New                |                  |
| FormAdd                |                     | 🔁 Remapped           | Add              |
| FormAttachment         |                     | 🔁 Remapped           | Attachment       |
| FormCalendar           |                     | 🔁 Remapped           | Calendar         |
| FormCheckmark          |                     | 🔁 Remapped           | Checkmark        |
| FormClock              |                     | 🔁 Remapped           | Clock            |
| FormClose              |                     | 🔁 Remapped           | Close            |
| FormCut                |                     | 🔁 Remapped           | Cut              |
| FormDown               |                     | 🔁 Remapped           | Down             |
| FormEdit               |                     | 🔁 Remapped           | Edit             |
| FormFilter             |                     | 🔁 Remapped           | Filter           |
| FormFolder             |                     | 🔁 Remapped           | Folder           |
| FormLocation           |                     | 🔁 Remapped           | Location         |
| FormLock               |                     | 🔁 Remapped           | Lock             |
| FormNext               |                     | 🔁 Remapped           | Right            |
| FormNextLink           |                     | 🔁 Remapped           | LinkNext         |
| FormPin                |                     | 🔁 Remapped           | Pin              |
| FormPrevious           |                     | 🔁 Remapped           | Left             |
| FormPreviousLink       |                     | 🔁 Remapped           | LinkPrev         |
| FormRefresh            |                     | 🔁 Remapped           | Refresh          |
| FormSchedule           |                     | 🔁 Remapped           | Calendar         |
| FormSearch             |                     | 🔁 Remapped           | Search           |
| FormSubtract           |                     | 🔁 Remapped           | Subtract         |
| FormTrash              |                     | 🔁 Remapped           | Trash            |
| FormUp                 |                     | 🔁 Remapped           | Up               |
| FormUpload             |                     | 🔁 Remapped           | Upload           |
| FormView               |                     | 🔁 Remapped           | View             |
| FormViewHide           |                     | 🔁 Remapped           | Hide             |
| ForwardTen             | ForwardTen          | ✅ Unchanged           |                  |
| Freebsd                |                     | ⚠️ Deprecated - Logo  |                  |
| Gallery                | Gallery             | ✅ Unchanged           |                  |
| Gamepad                | Gamepad             | ✅ Unchanged           |                  |
| Gateway                | Gateway             | ✅ Unchanged           |                  |
| Gatsbyjs               |                     | ⚠️ Deprecated - Logo  |                  |
| Gem                    | Gem                 | ✅ Unchanged           |                  |
| GenAI                  |                     | 🔁 Remapped           | AIGen            |
| GenAIFill              |                     | 🔁 Remapped           | AIGenFill        |
| Gift                   | Gift                | ✅ Unchanged           |                  |
| Github                 |                     | ⚠️ Deprecated - Logo  |                  |
| Globe                  | Globe               | ✅ Unchanged           |                  |
| Golang                 |                     | ⚠️ Deprecated - Logo  |                  |
| Google                 |                     | ⚠️ Deprecated - Logo  |                  |
| GooglePay              |                     | ⚠️ Deprecated - Logo  |                  |
| GooglePlay             |                     | ⚠️ Deprecated - Logo  |                  |
| GooglePlus             |                     | ⚠️ Deprecated - Logo  |                  |
| GoogleWallet           |                     | ⚠️ Deprecated - Logo  |                  |
|                        | Gpu                 | 🌟 New                |                  |
| GraphQl                |                     | ⚠️ Deprecated - Logo  |                  |
| Gremlin                |                     | ⚠️ Deprecated - Glyph |                  |
| Grid                   | Grid                | ✅ Unchanged           |                  |
| Grommet                |                     | ⚠️ Deprecated - Logo  |                  |
| Group                  | Group               | ✅ Unchanged           |                  |
| Grow                   | Grow                | ✅ Unchanged           |                  |
| Hadoop                 |                     | ⚠️ Deprecated - Logo  |                  |
| Halt                   | Halt                | ✅ Unchanged           |                  |
| Help                   | Help                | ✅ Unchanged           |                  |
| HelpBook               | HelpBook            | ✅ Unchanged           |                  |
| HelpOption             |                     | 🔁 Remapped           | Help             |
| Heroku                 |                     | ⚠️ Deprecated - Logo  |                  |
| Hide                   | Hide                | ✅ Unchanged           |                  |
| History                | History             | ✅ Unchanged           |                  |
| Home                   | Home                | ✅ Unchanged           |                  |
| HomeOption             |                     | 🔁 Remapped           | Home             |
| HomeRounded            |                     | 🔁 Remapped           | Home             |
| Horton                 |                     | ⚠️ Deprecated - Logo  |                  |
| Host                   | Host                | ✅ Unchanged           |                  |
| HostMaintenance        | HostMaintenance     | ✅ Unchanged           |                  |
| Hp                     |                     | ⚠️ Deprecated - Logo  |                  |
| Hpe                    |                     | ⚠️ Deprecated - Logo  |                  |
| HpeLabs                |                     | ⚠️ Deprecated - Logo  |                  |
| Hpi                    |                     | ⚠️ Deprecated - Logo  |                  |
| Html5                  |                     | ⚠️ Deprecated - Glyph |                  |
| IceCream               | IceCream            | ✅ Unchanged           |                  |
| Image                  | Image               | ✅ Unchanged           |                  |
| Impact                 | Impact              | ✅ Unchanged           |                  |
| Inbox                  | Inbox               | ✅ Unchanged           |                  |
| Indicator              |                     | 🔁 Remapped           | Location         |
| Info                   | Info                | ✅ Unchanged           |                  |
| Inherit                | Inherit             | ✅ Unchanged           |                  |
| InProgress             | InProgress          | ✅ Unchanged           |                  |
| Insecure               | Insecure            | ✅ Unchanged           |                  |
| Inspect                | Inspect             | ✅ Unchanged           |                  |
| Instagram              |                     | ⚠️ Deprecated - Logo  |                  |
| Install                | Install             | ✅ Unchanged           |                  |
| InstallOption          |                     | 🔁 Remapped           | Install          |
| Integration            | Integration         | ✅ Unchanged           |                  |
| InternetExplorer       |                     | ⚠️ Deprecated - Logo  |                  |
| Italic                 |                     | ⚠️ Deprecated - Glyph |                  |
| Iteration              | Iteration           | ✅ Unchanged           |                  |
| Java                   |                     | ⚠️ Deprecated - Glyph |                  |
| Js                     |                     | ⚠️ Deprecated - Glyph |                  |
| Key                    | Key                 | ✅ Unchanged           |                  |
| Keyboard               | Keyboard            | ✅ Unchanged           |                  |
| Kubernetes             |                     | ⚠️ Deprecated - Logo  |                  |
| Language               | Language            | ✅ Unchanged           |                  |
| Lastfm                 |                     | ⚠️ Deprecated - Logo  |                  |
| Launch                 |                     | 🔁 Remapped           | Deploy           |
| Layer                  | Layer               | ✅ Unchanged           |                  |
|                        | Left                | 🌟 New                |                  |
| License                |                     | 🔁 Remapped           | Certificate      |
| Like                   | Like                | ✅ Unchanged           |                  |
| LikeFill               | LikeFill            | ✅ Unchanged           |                  |
| LineChart              |                     | 🔁 Remapped           | ChartLine        |
| Link                   | Link                | ✅ Unchanged           |                  |
| LinkBottom             | LinkBottom          | ✅ Unchanged           |                  |
| LinkDown               |                     | 🔁 Remapped           | LinkBottom       |
| Linkedin               |                     | ⚠️ Deprecated - Logo  |                  |
| LinkedinOption         |                     | ⚠️ Deprecated - Logo  |                  |
| LinkNext               | LinkNext            | ✅ Unchanged           |                  |
|                        | LinkPrev            | 🌟 New                |                  |
| LinkPrevious           |                     | 🔁 Remapped           | LinkPrev         |
| LinkTop                | LinkTop             | ✅ Unchanged           |                  |
| LinkUp                 |                     | 🔁 Remapped           | LinkTop          |
| List                   | List                | ✅ Unchanged           |                  |
|                        | ListOrdered         | 🌟 New                |                  |
|                        | ListUnordered       | 🌟 New                |                  |
| Local                  | Local               | ✅ Unchanged           |                  |
| Location               | Location            | ✅ Unchanged           |                  |
| LocationPin            | LocationPin         | ✅ Unchanged           |                  |
| Lock                   | Lock                | ✅ Unchanged           |                  |
|                        | Lodging             | 🌟 New                |                  |
| Login                  | Login               | ✅ Unchanged           |                  |
| Logout                 | Logout              | ✅ Unchanged           |                  |
| Lounge                 | Lounge              | ✅ Unchanged           |                  |
| Magic                  | Magic               | ✅ Unchanged           |                  |
| Mail                   | Mail                | ✅ Unchanged           |                  |
| MailOption             |                     | 🔁 Remapped           | Mail             |
| Mandriva               |                     | ⚠️ Deprecated - Logo  |                  |
| Manual                 | Manual              | ✅ Unchanged           |                  |
| Map                    | Map                 | ✅ Unchanged           |                  |
|                        | MapAdd              | 🌟 New                |                  |
| MapLocation            |                     | 🔁 Remapped           | Map              |
| Mastercard             |                     | ⚠️ Deprecated - Logo  |                  |
| Medium                 |                     | ⚠️ Deprecated - Logo  |                  |
|                        | Meeting             | 🌟 New                |                  |
| Memory                 | Memory              | ✅ Unchanged           |                  |
| Menu                   | Menu                | ✅ Unchanged           |                  |
| Meta                   |                     | ⚠️ Deprecated - Logo  |                  |
| Microfocus             |                     | ⚠️ Deprecated - Logo  |                  |
| Microphone             | Microphone          | ✅ Unchanged           |                  |
|                        | Mode                | 🌟 New                |                  |
| Money                  | Money               | ✅ Unchanged           |                  |
| Monitor                | Monitor             | ✅ Unchanged           |                  |
| Monospace              |                     | ⚠️ Deprecated - Glyph |                  |
| Moon                   | Moon                | ✅ Unchanged           |                  |
| More                   | More                | ✅ Unchanged           |                  |
| MoreVertical           | MoreVertical        | ✅ Unchanged           |                  |
| Mouse                  | Mouse               | ✅ Unchanged           |                  |
| Multimedia             | Multimedia          | ✅ Unchanged           |                  |
| Multiple               | Multiple            | ✅ Unchanged           |                  |
| Music                  | Music               | ✅ Unchanged           |                  |
| Mysql                  |                     | ⚠️ Deprecated - Logo  |                  |
| Navigate               | Navigate            | ✅ Unchanged           |                  |
| Network                | Network             | ✅ Unchanged           |                  |
| NetworkDrive           | NetworkDrive        | ✅ Unchanged           |                  |
|                        | NetworkSwitch       | 🌟 New                |                  |
| New                    | New                 | ✅ Unchanged           |                  |
| NewWindow              | NewWindow           | ✅ Unchanged           |                  |
| Next                   |                     | 🔁 Remapped           | Right            |
| Node                   |                     | ⚠️ Deprecated - Logo  |                  |
| Nodes                  | Nodes               | ✅ Unchanged           |                  |
| Norton                 |                     | ⚠️ Deprecated - Logo  |                  |
| Note                   | Note                | ✅ Unchanged           |                  |
| Notes                  | Notes               | ✅ Unchanged           |                  |
| Notification           | Notification        | ✅ Unchanged           |                  |
| Npm                    |                     | ⚠️ Deprecated - Logo  |                  |
| ObjectGroup            | ObjectGroup         | ✅ Unchanged           |                  |
| ObjectUngroup          | ObjectUngroup       | ✅ Unchanged           |                  |
| OfflineStorage         | OfflineStorage      | ✅ Unchanged           |                  |
| Onedrive               |                     | ⚠️ Deprecated - Logo  |                  |
| Opera                  |                     | ⚠️ Deprecated - Logo  |                  |
| Optimize               | Optimize            | ✅ Unchanged           |                  |
| Oracle                 |                     | ⚠️ Deprecated - Logo  |                  |
| OrderedList            |                     | 🔁 Remapped           | ListOrdered      |
| Organization           | Organization        | ✅ Unchanged           |                  |
| Overview               | Overview            | ✅ Unchanged           |                  |
| Package                | Package             | ✅ Unchanged           |                  |
| Paint                  | Paint               | ✅ Unchanged           |                  |
| Pan                    | Pan                 | ✅ Unchanged           |                  |
| Pause                  | Pause               | ✅ Unchanged           |                  |
| PauseFill              | PauseFill           | ✅ Unchanged           |                  |
| Paypal                 |                     | ⚠️ Deprecated - Logo  |                  |
| Performance            | Performance         | ✅ Unchanged           |                  |
| PersonalComputer       | PersonalComputer    | ✅ Unchanged           |                  |
| Phone                  | Phone               | ✅ Unchanged           |                  |
| PhoneFlip              | PhoneFlip           | ✅ Unchanged           |                  |
| PhoneHorizontal        | PhoneHorizontal     | ✅ Unchanged           |                  |
| PhoneVertical          | PhoneVertical       | ✅ Unchanged           |                  |
| PieChart               |                     | 🔁 Remapped           | ChartPie         |
| PiedPiper              |                     | ⚠️ Deprecated - Logo  |                  |
| Pin                    | Pin                 | ✅ Unchanged           |                  |
| Pinterest              |                     | ⚠️ Deprecated - Logo  |                  |
| Plan                   |                     | 🔁 Remapped           | Calendar         |
| Play                   | Play                | ✅ Unchanged           |                  |
| PlayFill               | PlayFill            | ✅ Unchanged           |                  |
| Plug                   |                     | 🔁 Remapped           | Connect          |
| Pocket                 |                     | ⚠️ Deprecated - Logo  |                  |
| Power                  | Power               | ✅ Unchanged           |                  |
| PowerCycle             | PowerCycle          | ✅ Unchanged           |                  |
| PowerForceShutdown     | PowerForceShutdown  | ✅ Unchanged           |                  |
| PowerReset             | PowerReset          | ✅ Unchanged           |                  |
| PowerShutdown          |                     | 🔁 Remapped           | Power            |
| Previous               |                     | 🔁 Remapped           | Left             |
| Print                  | Print               | ✅ Unchanged           |                  |
| ProductHunt            |                     | ⚠️ Deprecated - Logo  |                  |
|                        | Progress            | 🌟 New                |                  |
| Projects               | Projects            | ✅ Unchanged           |                  |
| Qr                     | Qr                  | ✅ Unchanged           |                  |
| Radial                 |                     | 🔁 Remapped           | CircleEmpty      |
| RadialSelected         |                     | 🔁 Remapped           | CircleFill       |
| Raspberry              |                     | ⚠️ Deprecated - Logo  |                  |
| Reactjs                |                     | ⚠️ Deprecated - Logo  |                  |
| Reddit                 |                     | ⚠️ Deprecated - Logo  |                  |
| Redhat                 |                     | ⚠️ Deprecated - Logo  |                  |
| Redo                   | Redo                | ✅ Unchanged           |                  |
| Refresh                | Refresh             | ✅ Unchanged           |                  |
| Resources              | Resources           | ✅ Unchanged           |                  |
| Restaurant             | Restaurant          | ✅ Unchanged           |                  |
| Restroom               | Restroom            | ✅ Unchanged           |                  |
| RestroomMen            | RestroomMen         | ✅ Unchanged           |                  |
|                        | RestroomUnisex      | 🌟 New                |                  |
| RestroomWomen          | RestroomWomen       | ✅ Unchanged           |                  |
| Resume                 | Resume              | ✅ Unchanged           |                  |
| Return                 | Return              | ✅ Unchanged           |                  |
| Revert                 | Revert              | ✅ Unchanged           |                  |
| Rewind                 | Rewind              | ✅ Unchanged           |                  |
|                        | Right               | 🌟 New                |                  |
| Risk                   | Risk                | ✅ Unchanged           |                  |
| Robot                  | Robot               | ✅ Unchanged           |                  |
| RotateLeft             | RotateLeft          | ✅ Unchanged           |                  |
| RotateRight            | RotateRight         | ✅ Unchanged           |                  |
| Rss                    | Rss                 | ✅ Unchanged           |                  |
| Run                    | Run                 | ✅ Unchanged           |                  |
| SafariOption           |                     | ⚠️ Deprecated - Logo  |                  |
| SamsungPay             |                     | ⚠️ Deprecated - Logo  |                  |
| Sans                   | Sans                | ✅ Unchanged           |                  |
| Satellite              | Satellite           | ✅ Unchanged           |                  |
| Save                   | Save                | ✅ Unchanged           |                  |
| Scan                   | Scan                | ✅ Unchanged           |                  |
| Schedule               |                     | 🔁 Remapped           | Calendar         |
| ScheduleNew            |                     | ⚠️ Deprecated - Glyph |                  |
| SchedulePlay           |                     | ⚠️ Deprecated - Glyph |                  |
| Schedules              |                     | ⚠️ Deprecated - Glyph |                  |
| Sco                    |                     | ⚠️ Deprecated - Logo  |                  |
| Scorecard              | Scorecard           | ✅ Unchanged           |                  |
| Script                 | Script              | ✅ Unchanged           |                  |
| Sd                     | SD                  | ✅ Unchanged           |                  |
| Search                 | Search              | ✅ Unchanged           |                  |
| SearchAdvanced         | SearchAdvanced      | ✅ Unchanged           |                  |
| Secure                 | Secure              | ✅ Unchanged           |                  |
| Select                 | Select              | ✅ Unchanged           |                  |
| Selection              | Selection           | ✅ Unchanged           |                  |
| Semantics              | Semantics           | ✅ Unchanged           |                  |
| Send                   | Send                | ✅ Unchanged           |                  |
|                        | Sensor              | 🌟 New                |                  |
|                        | SensorLocked        | 🌟 New                |                  |
|                        | SensorOff           | 🌟 New                |                  |
| Server                 | Server              | ✅ Unchanged           |                  |
| ServerCluster          | ServerCluster       | ✅ Unchanged           |                  |
| Servers                | Servers             | ✅ Unchanged           |                  |
| ServicePlay            | ServicePlay         | ✅ Unchanged           |                  |
| Services               | Services            | ✅ Unchanged           |                  |
|                        | Settings            | 🌟 New                |                  |
| SettingsOption         |                     | 🔁 Remapped           | Settings         |
| Share                  | Share               | ✅ Unchanged           |                  |
| ShareOption            |                     | 🔁 Remapped           | Share            |
| ShareRounded           |                     | 🔁 Remapped           | Share            |
| Shield                 | Shield              | ✅ Unchanged           |                  |
|                        | ShieldCheck         | 🌟 New                |                  |
|                        | ShieldEmergency     | 🌟 New                |                  |
| ShieldSecurity         | ShieldSecurity      | ✅ Unchanged           |                  |
|                        | ShieldUnsecure      | 🌟 New                |                  |
| Shift                  | Shift               | ✅ Unchanged           |                  |
| Shop                   | Shop                | ✅ Unchanged           |                  |
| Sidebar                | Sidebar             | ✅ Unchanged           |                  |
| Sign                   | Sign                | ✅ Unchanged           |                  |
| Skype                  |                     | ⚠️ Deprecated - Logo  |                  |
| Slack                  |                     | ⚠️ Deprecated - Logo  |                  |
| Snapchat               |                     | ⚠️ Deprecated - Logo  |                  |
| Solaris                |                     | ⚠️ Deprecated - Logo  |                  |
| Sort                   |                     | ⚠️ Deprecated - Glyph |                  |
| Soundcloud             |                     | ⚠️ Deprecated - Logo  |                  |
| Spa                    | Spa                 | ✅ Unchanged           |                  |
| Spectrum               |                     | ⚠️ Deprecated - Logo  |                  |
| Split                  | Split               | ✅ Unchanged           |                  |
| Splits                 | Splits              | ✅ Unchanged           |                  |
| Spotify                |                     | ⚠️ Deprecated - Logo  |                  |
| Square                 |                     | ⚠️ Deprecated - Logo  |                  |
| StackOverflow          |                     | ⚠️ Deprecated - Logo  |                  |
| Stakeholder            | Stakeholder         | ✅ Unchanged           |                  |
| Star                   | Star                | 🔁 Remapped           | StarFill         |
|                        | StarFill            | 🌟 New                |                  |
| StarHalf               | StarHalf            | ✅ Unchanged           |                  |
|                        | StarHalfFill        | 🌟 New                |                  |
| StarOutline            |                     | 🔁 Remapped           | Star             |
| StatusCritical         | StatusCritical      | ✅ Unchanged           |                  |
| StatusCriticalSmall    |                     | 🔁 Remapped           | StatusCritical   |
| StatusDisabled         | StatusDisabled      | ✅ Unchanged           |                  |
| StatusDisabledSmall    |                     | 🔁 Remapped           | StatusDisabled   |
| StatusGood             | StatusGood          | ✅ Unchanged           |                  |
| StatusGoodSmall        |                     | 🔁 Remapped           | StatusGood       |
| StatusInfo             | StatusInfo          | ✅ Unchanged           |                  |
| StatusInfoSmall        |                     | 🔁 Remapped           | StatusInfo       |
| StatusPlaceholder      |                     | ⚠️ Deprecated - Glyph |                  |
| StatusPlaceholderSmall |                     | ⚠️ Deprecated - Glyph |                  |
| StatusUnknown          | StatusUnknown       | ✅ Unchanged           |                  |
| StatusUnknownSmall     |                     | 🔁 Remapped           | StatusUnknown    |
| StatusWarning          | StatusWarning       | ✅ Unchanged           |                  |
| StatusWarningSmall     |                     | 🔁 Remapped           | StatusWarning    |
| Steps                  | Steps               | ✅ Unchanged           |                  |
| StepsOption            |                     | 🔁 Remapped           | Steps            |
| Stop                   | Stop                | ✅ Unchanged           |                  |
| StopFill               | StopFill            | ✅ Unchanged           |                  |
| Storage                | Storage             | ✅ Unchanged           |                  |
| StreetView             | StreetView          | ✅ Unchanged           |                  |
| StrikeThrough          |                     | ⚠️ Deprecated - Glyph |                  |
| Stripe                 |                     | ⚠️ Deprecated - Logo  |                  |
| Subscript              |                     | ⚠️ Deprecated - Glyph |                  |
| Subtract               | Subtract            | ✅ Unchanged           |                  |
| SubtractCircle         |                     | 🔁 Remapped           | Subtract         |
| Sun                    | Sun                 | ✅ Unchanged           |                  |
| Superscript            |                     | ⚠️ Deprecated - Glyph |                  |
| Support                | Support             | ✅ Unchanged           |                  |
| Suse                   |                     | ⚠️ Deprecated - Logo  |                  |
| Swift                  |                     | ⚠️ Deprecated - Logo  |                  |
| Swim                   | Swim                | ✅ Unchanged           |                  |
| Switch                 | Switch              | ✅ Unchanged           |                  |
| Sync                   | Sync                | ✅ Unchanged           |                  |
| System                 | System              | ✅ Unchanged           |                  |
| Table                  | Table               | ✅ Unchanged           |                  |
| TableAdd               | TableAdd            | ✅ Unchanged           |                  |
|                        | TableAddColumn      | 🌟 New                |                  |
|                        | TableSearch         | 🌟 New                |                  |
| Tag                    | Tag                 | ✅ Unchanged           |                  |
| Tape                   | Tape                | ✅ Unchanged           |                  |
| TapeOption             |                     | 🔁 Remapped           | Tape             |
| Target                 | Target              | ✅ Unchanged           |                  |
| Task                   | Task                | ✅ Unchanged           |                  |
| Tasks                  |                     | 🔁 Remapped           | Progress         |
| Technology             | Technology          | ✅ Unchanged           |                  |
|                        | Temperature         | 🌟 New                |                  |
| Template               | Template            | ✅ Unchanged           |                  |
| Terminal               |                     | 🔁 Remapped           | Console          |
| Test                   | Test                | ✅ Unchanged           |                  |
| TestDesktop            | TestDesktop         | ✅ Unchanged           |                  |
| TextAlignCenter        |                     | ⚠️ Deprecated - Glyph |                  |
| TextAlignFull          |                     | ⚠️ Deprecated - Glyph |                  |
| TextAlignLeft          |                     | ⚠️ Deprecated - Glyph |                  |
| TextAlignRight         |                     | ⚠️ Deprecated - Glyph |                  |
| TextWrap               | TextWrap            | ✅ Unchanged           |                  |
|                        | Theme               | 🌟 New                |                  |
| Threads                |                     | ⚠️ Deprecated - Logo  |                  |
| Threats                | Threats             | ✅ Unchanged           |                  |
| ThreeD                 | ThreeD              | ✅ Unchanged           |                  |
| ThreeDffects           | ThreeDffects        | ✅ Unchanged           |                  |
| Ticket                 | Ticket              | ✅ Unchanged           |                  |
| Tiktok                 |                     | ⚠️ Deprecated - Logo  |                  |
| Time                   | Time                | ✅ Unchanged           |                  |
| Tip                    |                     | 🔁 Remapped           | ToolTip          |
| Toast                  |                     | ⚠️ Deprecated - Glyph |                  |
| Tools                  | Tools               | ✅ Unchanged           |                  |
| Tooltip                | Tooltip             | ✅ Unchanged           |                  |
| TopCorner              |                     | ⚠️ Deprecated - Glyph |                  |
| Train                  | Train               | ✅ Unchanged           |                  |
| Transaction            | Transaction         | ✅ Unchanged           |                  |
| Trash                  | Trash               | ✅ Unchanged           |                  |
| Tree                   | Tree                | 🔁 Remapped           | TreeNode         |
|                        | TreeNode            | 🌟 New                |                  |
| TreeOption             |                     | 🔁 Remapped           | Tree             |
| Trigger                | Trigger             | ✅ Unchanged           |                  |
| Trophy                 | Trophy              | ✅ Unchanged           |                  |
| Troubleshoot           |                     | 🔁 Remapped           | Tools            |
| Tty                    | Tty                 | ✅ Unchanged           |                  |
| Tumblr                 |                     | ⚠️ Deprecated - Logo  |                  |
| Turbolinux             |                     | ⚠️ Deprecated - Logo  |                  |
| Twitch                 |                     | ⚠️ Deprecated - Logo  |                  |
| Twitter                |                     | ⚠️ Deprecated - Logo  |                  |
| Ubuntu                 |                     | ⚠️ Deprecated - Logo  |                  |
| Underline              |                     | ⚠️ Deprecated - Glyph |                  |
| Undo                   | Undo                | ✅ Unchanged           |                  |
| Unlink                 | Unlink              | ✅ Unchanged           |                  |
| Unlock                 | Unlock              | ✅ Unchanged           |                  |
| UnorderedList          |                     | 🔁 Remapped           | ListUnordered    |
| Unsorted               | Unsorted            | ✅ Unchanged           |                  |
| Up                     | Up                  | ✅ Unchanged           |                  |
| Update                 | Update              | ✅ Unchanged           |                  |
| Upgrade                | Upgrade             | ✅ Unchanged           |                  |
| Upload                 | Upload              | ✅ Unchanged           |                  |
| UploadOption           |                     | 🔁 Remapped           | Upload           |
| UsbKey                 | UsbKey              | ✅ Unchanged           |                  |
| User                   | User                | ✅ Unchanged           |                  |
| UserAdd                | UserAdd             | ✅ Unchanged           |                  |
| UserAdmin              | UserAdmin           | ✅ Unchanged           |                  |
| UserExpert             | UserExpert          | ✅ Unchanged           |                  |
| UserFemale             | UserFemale          | ✅ Unchanged           |                  |
| UserManager            | UserManager         | ✅ Unchanged           |                  |
| UserNew                | UserNew             | ✅ Unchanged           |                  |
| UserPolice             | UserPolice          | ✅ Unchanged           |                  |
| UserSettings           | UserSettings        | ✅ Unchanged           |                  |
| UserWorker             | UserWorker          | ✅ Unchanged           |                  |
| Validate               | Validate            | ✅ Unchanged           |                  |
| Vend                   | Vend                | ✅ Unchanged           |                  |
| Venmo                  |                     | ⚠️ Deprecated - Logo  |                  |
| Video                  | Video               | ✅ Unchanged           |                  |
| View                   | View                | ✅ Unchanged           |                  |
| Vimeo                  |                     | ⚠️ Deprecated - Logo  |                  |
| VirtualMachine         | VirtualMachine      | ✅ Unchanged           |                  |
| VirtualStorage         | VirtualStorage      | ✅ Unchanged           |                  |
| Visa                   |                     | ⚠️ Deprecated - Logo  |                  |
| VmMaintenance          | VMMaintenance       | ✅ Unchanged           |                  |
| Vmware                 |                     | ⚠️ Deprecated - Logo  |                  |
| Volume                 | Volume              | ✅ Unchanged           |                  |
| VolumeControl          |                     | 🔁 Remapped           | Dial             |
| VolumeLow              | VolumeLow           | ✅ Unchanged           |                  |
| VolumeMute             | VolumeMute          | ✅ Unchanged           |                  |
| Vulnerability          | Vulnerability       | ✅ Unchanged           |                  |
| Waypoint               | Waypoint            | ✅ Unchanged           |                  |
| Webcam                 | Webcam              | ✅ Unchanged           |                  |
| WeChat                 |                     | ⚠️ Deprecated - Logo  |                  |
| WhatsApp               |                     | ⚠️ Deprecated - Logo  |                  |
| Wheelchair             | Wheelchair          | ✅ Unchanged           |                  |
| WheelchairActive       | WheelchairActive    | ✅ Unchanged           |                  |
| Wifi                   | Wifi                | ✅ Unchanged           |                  |
|                        | WifiLocked          | 🌟 New                |                  |
| WifiLow                | WifiLow             | ✅ Unchanged           |                  |
| WifiMedium             | WifiMedium          | ✅ Unchanged           |                  |
| WifiNone               | WifiNone            | ✅ Unchanged           |                  |
|                        | WifiOff             | 🌟 New                |                  |
| Windows                |                     | ⚠️ Deprecated - Logo  |                  |
| WindowsLegacy          |                     | ⚠️ Deprecated - Logo  |                  |
| Wordpress              |                     | ⚠️ Deprecated - Logo  |                  |
| Workshop               | Workshop            | ✅ Unchanged           |                  |
| X                      |                     | ⚠️ Deprecated - Logo  |                  |
| Xing                   |                     | ⚠️ Deprecated - Logo  |                  |
| Yoga                   | Yoga                | ✅ Unchanged           |                  |
| Youtube                |                     | ⚠️ Deprecated - Logo  |                  |
| Zoom                   |                     | ⚠️ Deprecated - Logo  |                  |
| ZoomIn                 | ZoomIn              | ✅ Unchanged           |                  |
| ZoomOut                | ZoomOut             | ✅ Unchanged           |                  |

---

## 4. Review Checklist

- [ ] Confirm all deprecated icons have been removed or replaced.  
- [ ] Verify new icon names align with design tokens or semantic categories.  
- [ ] Check build logs for any unresolved imports.  
- [ ] Review icon visuals in UI to ensure consistency with system scale and color inheritance.

---

## 5. Communication Notes

- **Developers:** Use only icons from `HPE icons library` going forward.   
- **Designers:** Ensure handoff and documentation reference only new icon names and visual examples.
