# Changelog

> [!NOTE]
> Starting with PrimeNG 22, the changelog is available at [primeng.dev/changelog](https://primeng.dev/changelog/). This file covers PrimeNG 21.x and earlier only.

Long Term Support releases: [CHANGELOG-LTS](./changelog-lts/CHANGELOG-LTS.md)

## [21.1.9](https://github.com/primefaces/primeng/tree/21.1.9) (2026-06-04)
[Full Changelog](https://github.com/primefaces/primeng/compare/21.1.8...21.1.9)

**Fixed bugs:**
- Component: p-calendar type error when showTime and keepInvalid [#12329](https://github.com/primefaces/primeng/issues/12329)

## [21.1.8](https://github.com/primefaces/primeng/tree/21.1.8) (2026-05-18)
[Full Changelog](https://github.com/primefaces/primeng/compare/21.1.7...21.1.8)

**Fixed bugs:**
- CSP errors caused by Drawer [#18910](https://github.com/primefaces/primeng/issues/18910)

## [21.1.7](https://github.com/primefaces/primeng/tree/21.1.7) (2026-05-12)
[Full Changelog](https://github.com/primefaces/primeng/compare/21.1.6...21.1.7)

**Fixed bugs:**
- p-autocomplete multi-select chips become desynchronized when model is mutated externally [#19248](https://github.com/primefaces/primeng/issues/19248)

## [21.1.6](https://github.com/primefaces/primeng/tree/21.1.6) (2026-04-13)
[Full Changelog](https://github.com/primefaces/primeng/compare/21.1.5...21.1.6)

**Fixed bugs:**
- v21 accordion creates scrolling out of the DOM [#19229](https://github.com/primefaces/primeng/issues/19229)

## [21.1.5](https://github.com/primefaces/primeng/tree/21.1.5) (2026-04-01)
[Full Changelog](https://github.com/primefaces/primeng/compare/21.1.4...21.1.5)

**Fixed bugs:**
- Drawer does not close on outside click in zone mode [#19514](https://github.com/primefaces/primeng/issues/19514)

## [21.1.4](https://github.com/primefaces/primeng/tree/21.1.4) (2026-03-27)
[Full Changelog](https://github.com/primefaces/primeng/compare/21.1.3...21.1.4)

**Fixed bugs:**
- p-orderList: controlsPosition="right" not working anymore in PrimeNG 21 [#19505](https://github.com/primefaces/primeng/issues/19505)

## [21.1.3](https://github.com/primefaces/primeng/tree/21.1.3) (2026-03-04)
[Full Changelog](https://github.com/primefaces/primeng/compare/21.1.2...21.1.3)

**Fixed bugs:**
- Menu | Component is not destroyed on navigation [#19455](https://github.com/primefaces/primeng/issues/19455)

## [21.1.2](https://github.com/primefaces/primeng/tree/21.1.2) (2026-03-03)
[Full Changelog](https://github.com/primefaces/primeng/compare/21.1.1...21.1.2)

**Fixed bugs:**
- Overlay | Consider mousedown to hide overlays [#17674](https://github.com/primefaces/primeng/issues/17674)
- Menu | Problems with overlay positioning [#19362](https://github.com/primefaces/primeng/issues/19362)
- SplitButton | MenuItems Tooltip not showing [#19443](https://github.com/primefaces/primeng/issues/19443)
- AutoComplete | Selected option is not cleared when forceSelection is set to true [#19438](https://github.com/primefaces/primeng/issues/19438)
- Drawer | Regression; Flicker when clicking the close button inside the drawer [#19367](https://github.com/primefaces/primeng/issues/19367)
- Select | With virtual scroll and filter, option list gets hidden after clearing filter one by one [#19442](https://github.com/primefaces/primeng/issues/19442)

## [21.1.1](https://github.com/primefaces/primeng/tree/21.1.1) (2026-01-28)
[Full Changelog](https://github.com/primefaces/primeng/compare/21.1.0...21.1.1)

**Reverted:**
- InputMask | Removed unintended deprecation

## [21.1.0](https://github.com/primefaces/primeng/tree/21.1.0) (2026-01-28)
[Full Changelog](https://github.com/primefaces/primeng/compare/21.0.4...21.1.0)

**Fixed bugs:**
- Dialog | .p-overflow-hidden not removed from body when closing conditionally displayed modal dialog [#19251](https://github.com/primefaces/primeng/issues/19251)
- Block UI doesn't work with Card with ngtemplate #header [#19276](https://github.com/primefaces/primeng/issues/19276)
- Memory Leak in BaseComponent [#19249](https://github.com/primefaces/primeng/issues/19249)
- p-menu Keyboard Navigation broken [#19313](https://github.com/primefaces/primeng/issues/19313)
- Autocomplete v21.0.2 with ForceSelection does not work with minQueryLength [#19218](https://github.com/primefaces/primeng/issues/19218)
- TreeSelect: #filtericon template is not applied [#19316](https://github.com/primefaces/primeng/issues/19316)
- Listbox: aria-multiselectable always true [#19304](https://github.com/primefaces/primeng/issues/19304)
- Issue Title [#19292](https://github.com/primefaces/primeng/issues/19292)
- v21 DynamicDialog Memory Leak [#19227](https://github.com/primefaces/primeng/issues/19227)
- Dialog: headerTemplate should receive ariaLabelledBy in context [#19333](https://github.com/primefaces/primeng/issues/19333)
- Add componentName across all components and register Tab/TabList/TabPanel/TabPanels in GlobalPassThrough [#19329](https://github.com/primefaces/primeng/issues/19329)

**New features:**
- Mask support for Calendar [#1426](https://github.com/primefaces/primeng/issues/1426)
- Component: Tooltip. Add ability to enable tooltip only if element has ellipsis (three dots in the end of text element) [#12246](https://github.com/primefaces/primeng/issues/12246)
- Touch events support for Tooltip [#8454](https://github.com/primefaces/primeng/issues/8454)


## [21.0.4](https://github.com/primefaces/primeng/tree/21.0.4) (2026-01-19)
[Full Changelog](https://github.com/primefaces/primeng/compare/21.0.3...21.0.4)

**Fixed bugs:**
- MultiSelect | cannot disable maxSelectedLabels anymore [#19272](https://github.com/primefaces/primeng/issues/19272)
- PickList | showSourceFilter/showTargetFilter not working in v20 [#19252](https://github.com/primefaces/primeng/issues/19252)
- Menu | popup breaks with appendTo="body" and routerLink/navigation [#19213](https://github.com/primefaces/primeng/issues/19213)
- AutoComplete | onAdd not triggered on Enter key in v20 [#19231](https://github.com/primefaces/primeng/issues/19231)
- Menu | PT option item does not work [#19286](https://github.com/primefaces/primeng/issues/19286)
- Table | column resizing behaves in reverse direction in RTL mode [#19290](https://github.com/primefaces/primeng/issues/19290)
- InputText | pSize property should allow undefined [#19297](https://github.com/primefaces/primeng/issues/19297)

## [21.0.3](https://github.com/primefaces/primeng/tree/21.0.3) (2026-01-14)
[Full Changelog](https://github.com/primefaces/primeng/compare/21.0.2...21.0.3)

**Fixed bugs:**
- Message | missing PT prop contentWrapper [#19234](https://github.com/primefaces/primeng/issues/19234)
- DatePicker | cannot set pt w/motionOptions [#19233](https://github.com/primefaces/primeng/issues/19233)
- Table cell editing: Tab key navigation regression in v21 [#19236](https://github.com/primefaces/primeng/issues/19236)

## [21.0.2](https://github.com/primefaces/primeng/tree/21.0.2) (2025-12-15)
[Full Changelog](https://github.com/primefaces/primeng/compare/21.0.1...21.0.2)

**New Features:**
- New package: `@primeng/mcp` [#19200](https://github.com/primefaces/primeng/issues/19200)

**Fixed bugs:**
- Menu | overlay positioning is wrong [#19191](https://github.com/primefaces/primeng/issues/19191)
- TreeTable: emptymessage doesn't display [#19180](https://github.com/primefaces/primeng/issues/19180)
- DynamicDialog cannot be closed [#19186](https://github.com/primefaces/primeng/issues/19186)
- Table v21 / pSortableColumn: invalid role attribute [#19199](https://github.com/primefaces/primeng/issues/19199)
- AutoComplete selects the incorrect option if the input matches an available option [#17699](https://github.com/primefaces/primeng/issues/17699)
- Autocomplete doesn't emit onClear with forceSelection set on [#18592](https://github.com/primefaces/primeng/issues/18592)
- Trying to install PrimeNg 21 in Stackblitz crashes [#19203](https://github.com/primefaces/primeng/issues/19203)
- Content of BlockUI 21 is always visible [#19208](https://github.com/primefaces/primeng/issues/19208)
- DynamicDialog does not emit onClose on pressing ESC or close icon [#19196](https://github.com/primefaces/primeng/issues/19196)
- Fieldset: onAfterToggle only triggers on closing animation [#19192](https://github.com/primefaces/primeng/issues/19192)
- Missing role "progressbar" on progressbar component [#19195](https://github.com/primefaces/primeng/issues/19195)
- Duplicate text in Angular Animate On Scroll Directive in llms.txt [#19181](https://github.com/primefaces/primeng/issues/19181)
- chatgpt llm file request issue [#19206](https://github.com/primefaces/primeng/issues/19206)

## [21.0.1](https://github.com/primefaces/primeng/tree/21.0.1) (2025-12-04)
[Full Changelog](https://github.com/primefaces/primeng/compare/21.0.0...21.0.1)

**Fixed bugs:**
- SplitButton animation is not working as expected [#19174](https://github.com/primefaces/primeng/issues/19174)

## [21.0.0](https://github.com/primefaces/primeng/tree/21.0.0) (2025-12-04)
[Full Changelog](https://github.com/primefaces/primeng/compare/21.0.0-rc.1...21.0.0)

**Fixed bugs:**
- Backspace event not working in Input Otp component [#19172](https://github.com/primefaces/primeng/issues/19172)
- Align Tree Selection with TreeTable [#18899](https://github.com/primefaces/primeng/issues/18899)

## [21.0.0-rc.1](https://github.com/primefaces/primeng/tree/21.0.0-rc.1) (2025-12-03)
[Full Changelog](https://github.com/primefaces/primeng/compare/21.0.0-beta.1...21.0.0-rc.1)

**Fixed bugs:**
- v21beta1 Bad Dynamic Updating of Button Labels and Icons [#19123](https://github.com/primefaces/primeng/issues/19123)
- [v20] & [v21] Tree component is very slow when using DragDrop feature [#19122](https://github.com/primefaces/primeng/issues/19122)
- v21beta1 Table Column Filters display partially out of view [#19117](https://github.com/primefaces/primeng/issues/19117)
- v21beta1 Table Column Filters dropdowns fail to reset [#19118](https://github.com/primefaces/primeng/issues/19118)
- ConfirmPopup alignment and change detection issues when multiple popups are opened [#19129](https://github.com/primefaces/primeng/issues/19129)
- ConfirmPopup issue with focusTrap [#19104](https://github.com/primefaces/primeng/issues/19104)
- Items should be rendered correctly during scrolling in VirtualScroller [#19142](https://github.com/primefaces/primeng/issues/19142)
- OTP Input not editable when default value is set [#19071](https://github.com/primefaces/primeng/issues/19071)
- InputMask label overlaps Input after patchValue [#19096](https://github.com/primefaces/primeng/issues/19096)
- CascadeSelect floatlabel jumps on clicking [#19148](https://github.com/primefaces/primeng/issues/19148)
- TreeSelect floatlabel jumps on clicking [#19147](https://github.com/primefaces/primeng/issues/19147)
- Table & TreeTable | Selection is not cleared on outside click when contextmenu enabled [#19149](https://github.com/primefaces/primeng/issues/19149)
- Update focused option after reordering in Listbox [#19144](https://github.com/primefaces/primeng/issues/19144)
- Knob component becomes very slow when used with Reactive Forms [#19171](https://github.com/primefaces/primeng/issues/19171)
- Tree Component Docs incorrectly refer to the empty message template as "emptyMessage" instead of "empty" [#19135](https://github.com/primefaces/primeng/issues/19135)

**New Features:**
- Tree | Add contextMenu selection support [#19143](https://github.com/primefaces/primeng/issues/19143)
- Update MenuItem API [#19145](https://github.com/primefaces/primeng/issues/19145)

**Enhancements:**
- Add motion support and rendering control to TieredMenu [#19146](https://github.com/primefaces/primeng/issues/19146)

## [21.0.0-beta.1](https://github.com/primefaces/primeng/tree/21.0.0-beta.1) (2025-11-25)
[Full Changelog](https://github.com/primefaces/primeng/compare/20.3.0...21.0.0-beta.1)

**Deprecated:**
- Deprecate legacy animation properties [#19107](https://github.com/primefaces/primeng/issues/19107)

**New Features:**
- Add unstyled support to components [#19036](https://github.com/primefaces/primeng/issues/19036)

**Enhancements:**
- Rename directive pass-through inputs for naming consistency [#19085](https://github.com/primefaces/primeng/issues/19085)
- New Animations Implementations [#18978](https://github.com/primefaces/primeng/issues/18978)
- Support for Angular v21 [#19095](https://github.com/primefaces/primeng/issues/19095)

**Fixed bugs:**
- Picklist Target Not Updated [#18997](https://github.com/primefaces/primeng/issues/18997)
- InputOTP integerOnly does not use numeric inputmode (alphanumeric keyboard shows on mobile) [#19066](https://github.com/primefaces/primeng/issues/19066)
- Button: SSR error after passthrough changes [#19083](https://github.com/primefaces/primeng/issues/19083)
- Blank MultiSelect with VirtualScroll after selecting options [#19078](https://github.com/primefaces/primeng/issues/19078)
- Wrong "for" attribute in docs in the apps/showcase/doc/textarea/floatlabeldoc.ts file [#18947](https://github.com/primefaces/primeng/issues/18947)
- [Doc] Passthrough guide page not found [#19066](https://github.com/primefaces/primeng/issues/19066)
- Missing tooltip role since Prime 20 [#19048](https://github.com/primefaces/primeng/issues/19048)

## [20.4.0](https://github.com/primefaces/primeng/tree/20.4.0) (2025-12-04)
[Full Changelog](https://github.com/primefaces/primeng/compare/20.3.0...20.4.0)

**Fixed bugs:**
- Listbox: checkbox, properly hides toggle-all checkbox when showToggleAll is combined with filter [#19169](https://github.com/primefaces/primeng/issues/19169)
- Knob component becomes very slow when used with Reactive Forms [#19170](https://github.com/primefaces/primeng/issues/19170)
- Tree component is very slow when using DragDrop feature [#19168](https://github.com/primefaces/primeng/issues/19168)
- TreeSelect floatlabel jumps on clicking [#19167](https://github.com/primefaces/primeng/issues/19167)
- CascadeSelect floatlabel jumps on clicking [#19166](https://github.com/primefaces/primeng/issues/19166)
- Missing tooltip role since Prime 20 [#19048](https://github.com/primefaces/primeng/issues/19048)
- Autocomplete - Error clear input with showClear option [#18976](https://github.com/primefaces/primeng/issues/18976)
- Listbox ignores showToggleAll false value when filter is enabled [#19156](https://github.com/primefaces/primeng/issues/19156)
- Button: SSR error after passthrough changes [#19070](https://github.com/primefaces/primeng/issues/19070)
- Picklist Target Not Updated [#18997](https://github.com/primefaces/primeng/issues/18997)
- InputOTP integerOnly does not use numeric inputmode (alphanumeric keyboard shows on mobile) [#19083](https://github.com/primefaces/primeng/issues/19083)
- Blank MultiSelect with VirtualScroll after selecting options [#19078](https://github.com/primefaces/primeng/issues/19078)
- Backspace event not working in Input Otp component again (Mobile / Android) [#19155](https://github.com/primefaces/primeng/issues/19155)
- OTP Input not editable when default value is set [#19162](https://github.com/primefaces/primeng/issues/19162)
- Items should be rendered correctly during scrolling in VirtualScroller [#19161](https://github.com/primefaces/primeng/issues/19161)
- Update focused option after reordering in Listbox [#19163](https://github.com/primefaces/primeng/issues/19163)
- InputMask label overlaps Input after patchValue [#19165](https://github.com/primefaces/primeng/issues/19165)
- Wrong "for" attribute in docs in the apps/showcase/doc/textarea/floatlabeldoc.ts file [#18947](https://github.com/primefaces/primeng/issues/18947)
- [Doc] Passthrough guide page not found [#19066](https://github.com/primefaces/primeng/issues/19066)
- Tree Component Docs incorrectly refer to the empty message template as "emptyMessage" instead of "empty" [#19164](https://github.com/primefaces/primeng/issues/19164)


## [20.3.0](https://github.com/primefaces/primeng/tree/20.3.0) (2025-10-31)
[Full Changelog](https://github.com/primefaces/primeng/compare/20.3.0-rc.1...20.3.0)

**Fixed bugs:**
- CSP Trusted Types fails for BadgeDirective [#19035](https://github.com/primefaces/primeng/issues/19035)
- Data Table column filter styles broken [#19037](https://github.com/primefaces/primeng/issues/19037)
- DatePicker selectionMode="range" timing error [#18479](https://github.com/primefaces/primeng/issues/18479)
- v20.3rc1 Dynamic Dialog width/height values ignored [#19049](https://github.com/primefaces/primeng/issues/19049)
- TreeView single selection mode not working in 20.3 rc 1 [#19040](https://github.com/primefaces/primeng/issues/19040)
- InputText nested within Select Component does not focus on click [#19047](https://github.com/primefaces/primeng/issues/19047)
- PrimeNGConfigType is not exported in public_api [#19052](https://github.com/primefaces/primeng/issues/19052)

## [20.3.0-rc.1](https://github.com/primefaces/primeng/tree/20.3.0-rc.1) (2025-10-27)
[Full Changelog](https://github.com/primefaces/primeng/compare/20.2.0...20.3.0-rc.1)

**Fixed bugs:**
- pFocusTrap doesn't work with Drawer [#19005](https://github.com/primefaces/primeng/issues/19005)
- Scroller/Tree/TreeTable/Table: VirtualScrolling does not work after upgrading to PrimeNG 18 from 17.18.12 [#17102](https://github.com/primefaces/primeng/issues/17102)
- DnD Tree is not working as expected [#18952](https://github.com/primefaces/primeng/issues/18952)
- OrderList | filtericon & filter templates do not work [#19027](https://github.com/primefaces/primeng/issues/19027)

**Implemented New Features and Enhancements:**
- New Directive | pBind [\#18956](https://github.com/primefaces/primeng/issues/18956)
- PassThrough Implementation [\#19020](https://github.com/primefaces/primeng/issues/19020)
- Datepicker - Add buttonbar template [\#18980](https://github.com/primefaces/primeng/issues/18980)

## [20.2.0](https://github.com/primefaces/primeng/tree/20.2.0) (2025-09-26)
[Full Changelog](https://github.com/primefaces/primeng/compare/20.1.2...20.2.0)

**PrimeUIX Changelog**
Enhancements via the PrimeUIX packages that PrimeNG utilizes internally. 
- [#Styles](https://github.com/primefaces/primeuix/milestone/28?closed=1)
- [#Themes](https://github.com/primefaces/primeuix/milestone/29?closed=1)

**Fixed bugs:**
- Table: Performance degradation for the table with pFrozenColumn [#15922](https://github.com/primefaces/primeng/issues/15922)
- Autocomplete: Do not clear input on Backspace [#16570](https://github.com/primefaces/primeng/issues/16570)
- Autocomplete: can't display labels [#17332](https://github.com/primefaces/primeng/issues/17332)
- Autocomplete: An infinite loop freezes the application [#17639](https://github.com/primefaces/primeng/issues/17639)
- Drawer: Conflict between drawer .p-overlay-mask styles and table loading mask [#17687](https://github.com/primefaces/primeng/issues/17687)
- Rating: Changing the rating component from inline-flex to flex is causing issues [#17744](https://github.com/primefaces/primeng/issues/17744)
- Tabs: p-tabs removes content from the DOM [#17935](https://github.com/primefaces/primeng/issues/17935)
- Password: Long password overlaps with clear button [#17939](https://github.com/primefaces/primeng/issues/17939)
- Menu: Ripple leaking outside of items with radius [#18008](https://github.com/primefaces/primeng/issues/18008)
- Button: Using loadingIcon attribute on a button breaks icon attribute [#18105](https://github.com/primefaces/primeng/issues/18105)
- Table: Styling issues when using frozen columns [#18138](https://github.com/primefaces/primeng/issues/18138)
- Select: Selected item disabled and not showing selected item template [#18157](https://github.com/primefaces/primeng/issues/18157)
- Type information for dynamic dialog positions is outdated [#18160](https://github.com/primefaces/primeng/issues/18160)
- Autocomplete: Multiple does not display selected labels [#18219](https://github.com/primefaces/primeng/issues/18219)
- ConfirmDialog: baseZindex not applied correctly [#18364](https://github.com/primefaces/primeng/issues/18364)
- Select and TreeSelect: Detached dom element issues that cause memory leaks [#18378](https://github.com/primefaces/primeng/issues/18378)
- Menu Components: Keyboard navigation broken when using custom template [#18380](https://github.com/primefaces/primeng/issues/18380)
- Table: Cannot set autoSize from ScrollerOptions [#18381](https://github.com/primefaces/primeng/issues/18381)
- p-tableCheckbox: Overrides aria-label on re-render [#18385](https://github.com/primefaces/primeng/issues/18385)
- RadioButton: Invalid aria attribute "aria-checked" [#18412](https://github.com/primefaces/primeng/issues/18412)
- TreeTable: Remove restricted aria attributes [#18434](https://github.com/primefaces/primeng/issues/18434)
- Dialog: Can't close using ESC key when focus is on p-dropdown or p-multiSelect [#18439](https://github.com/primefaces/primeng/issues/18439)
- DatePicker: selectionMode="range" timing error [#18479](https://github.com/primefaces/primeng/issues/18479)
- DatePicker: Setting seconds when showTime is true and showSeconds is false [#18567](https://github.com/primefaces/primeng/issues/18567)
- ConfirmDialog: Reusing p-confirmationdialog [#18602](https://github.com/primefaces/primeng/issues/18602)
- Select: Clear icon in wrong position when inside an inputgroup [#18693](https://github.com/primefaces/primeng/issues/18693)
- Tabs: TabList next button visibility issue [#18711](https://github.com/primefaces/primeng/issues/18711)
- Tree: Missing .p-tree-node-droppoint class in base style [#18712](https://github.com/primefaces/primeng/issues/18712)
- Wrong typings in 20.x release [#18717](https://github.com/primefaces/primeng/issues/18717)
- ContextMenu: Menu is not closed when user clicks outside with triggerEvent="click" [#18726](https://github.com/primefaces/primeng/issues/18726)
- MultiSelect: Incorrectly adding p-variant-filled class [#18737](https://github.com/primefaces/primeng/issues/18737)
- Accordion: Ripple effect appears in wrong location [#18749](https://github.com/primefaces/primeng/issues/18749)
- Message, Tag: severity typing issue [#18757](https://github.com/primefaces/primeng/issues/18757)
- Tree: It's now impossible to switch different nodes position at the same level [#18782](https://github.com/primefaces/primeng/issues/18782)
- Table: Not showing loading in PrimeNG 20 [#18786](https://github.com/primefaces/primeng/issues/18786)
- Select: Selection is not shown if Option is marked as disabled [#18807](https://github.com/primefaces/primeng/issues/18807)
- TreeTable: Missing bottom border with showGridLines [#18808](https://github.com/primefaces/primeng/issues/18808)
- Dialog: focusOnShow does not work [#18816](https://github.com/primefaces/primeng/issues/18816)
- Select: EmptyFilterMessage does not work with virtualscroll [#18821](https://github.com/primefaces/primeng/issues/18821)
- PanelMenu: Icons and badges in sub-menus do not appear in 20.1.x [#18833](https://github.com/primefaces/primeng/issues/18833)
- Autocomplete: Problems with attribute disabled set to true [#18834](https://github.com/primefaces/primeng/issues/18834)
- Menu: sanitizeHtml is undefined because inject() is called outside the injection context [#18836](https://github.com/primefaces/primeng/issues/18836)
- Theme Designer: Still imports from @primeng/themes [#18838](https://github.com/primefaces/primeng/issues/18838)
- Table: pFrozenColumn won't work properly if it's not in view on first loading [#18842](https://github.com/primefaces/primeng/issues/18842)
- ListBox: Scrolling issues with virtual scroll [#18845](https://github.com/primefaces/primeng/issues/18845)
- Editor: Add support for missing events [#18855](https://github.com/primefaces/primeng/issues/18855)
- Dialog: Incorrect aria-label for the maximize button when maximized [#18859](https://github.com/primefaces/primeng/issues/18859)
- CascadeSelect: fluid prop applies min-width: 100% to submenus instead of only root menu [#18884](https://github.com/primefaces/primeng/issues/18884)
- Autocomplete: Extended support for chips replacement [#18923](https://github.com/primefaces/primeng/issues/18923)
- Picklist: Drag&Drop issues [#18931](https://github.com/primefaces/primeng/issues/18931)
- Orderlist & Picklist: add dataKey input [#18932](https://github.com/primefaces/primeng/issues/18932)
- pClass: New Directive [#18934](https://github.com/primefaces/primeng/issues/18934)

## [20.1.2](https://github.com/primefaces/primeng/tree/20.1.2) (2025-09-15)
[Full Changelog](https://github.com/primefaces/primeng/compare/20.1.1...20.1.2)

**Fixed bugs:**
- Scroller | height override issue [#18874](https://github.com/primefaces/primeng/issues/18874)
- fix/restore autofocus on focusOnShow property [#18839](https://github.com/primefaces/primeng/issues/18839)

## [20.1.1](https://github.com/primefaces/primeng/tree/20.1.1) (2025-09-02)
[Full Changelog](https://github.com/primefaces/primeng/compare/20.1.0...20.1.1)

**Fixed bugs:**
- InputNumber - incrementButtonClass and decrementButtonClass ignored in horizontal layout [#18823](https://github.com/primefaces/primeng/issues/18823)
- StyleClass | update enter logic [#18829](https://github.com/primefaces/primeng/issues/18829)
- IconField | styling inconsistent when used with InputMask [#18804](https://github.com/primefaces/primeng/issues/18804)

## [20.1.0](https://github.com/primefaces/primeng/tree/20.1.0) (2025-09-01)
[Full Changelog](https://github.com/primefaces/primeng/compare/20.0.1...20.1.0)

**Fixed bugs:**
- Missing Module in Drawer Documentation [#18457](https://github.com/primefaces/primeng/issues/18457)
- PickList: Source and target listbox missing aria-label [#17453](https://github.com/primefaces/primeng/issues/17453)
- Autocomplete when multiple=true and typeahead=false ignores unique=true [#18534](https://github.com/primefaces/primeng/issues/18534)
- Tabs not displaying correctly on mobile screen [#18714](https://github.com/primefaces/primeng/issues/18714)
- Textarea with Float Label: Label does not float if initial value is not empty [#18665](https://github.com/primefaces/primeng/issues/18665)
- Accordion Console Warning [#18741](https://github.com/primefaces/primeng/issues/18741)
- CSP nonce applied after appending element (regression) [#18632](https://github.com/primefaces/primeng/issues/18632)
- TreeSelect showClear option is not centered [#18735](https://github.com/primefaces/primeng/issues/18735)
- InputMask width issue w/inputGroup [#18765](https://github.com/primefaces/primeng/issues/18765)
- TieredMenu: Cannot read properties of undefined (reading 'parent') when using arrow-left [#18773](https://github.com/primefaces/primeng/issues/18773)
- pStyleClass | Use includes() instead of strict equality for enterActiveClass check [#18813](https://github.com/primefaces/primeng/issues/18813)
- InputNumber of type integeronly accepts floating point number in Copy&Paste actions [#18778](https://github.com/primefaces/primeng/issues/18778)
- Dataview's paginator doesn't have correct styling CSS classes [#18812](https://github.com/primefaces/primeng/issues/18812)
- IconField | styling inconsistent when used with InputMask [#18804](https://github.com/primefaces/primeng/issues/18804)
- StyleClass | hideOnResize support [#18824](https://github.com/primefaces/primeng/issues/18824)
- Fix Dataview Remove redundant class binding [#18460](https://github.com/primefaces/primeng/issues/18460)
- Dialog: Escape listener closes everything always [#16955](https://github.com/primefaces/primeng/issues/16955)
- ListBox filter input width does not match component's width [#18707](https://github.com/primefaces/primeng/issues/18707)
- Select: Select field becomes invalid/dirty before releasing selected option [#18802](https://github.com/primefaces/primeng/issues/18802)
- The minus icon in indeterminate checkbox is not visible in v20.0.1 [#18791](https://github.com/primefaces/primeng/issues/18791)

## ![LTS](https://www.primefaces.org/wp-content/uploads/2020/01/lts-icon-24.png "PrimeNG LTS") [19.1.5-lts](https://www.npmjs.com/package/primeng/v/19.1.5-lts) (2025-08-19)

**Fixed bugs:**
- ConfirmDialog: ignored acceptButtonProps [\#17932](https://github.com/primefaces/primeng/issues/17932)
- CSP nonce applied after appending element (regression) [\#18758](https://github.com/primefaces/primeng/issues/18758)
- Picklist | p-picklist component isn’t triggering the onTargetSelect and onSourceSelect events when an item is selected via mouse interaction. [\#18720](https://github.com/primefaces/primeng/issues/18720)

## [20.0.1](https://github.com/primefaces/primeng/tree/20.0.1) (2025-07-28)
[Full Changelog](https://github.com/primefaces/primeng/compare/20.0.0...20.0.1)

**Fixed bugs:**
- Broken link in docs [#18695](https://github.com/primefaces/primeng/issues/18695)
- Checkbox: icon template does not work when written as #icon [#18284](https://github.com/primefaces/primeng/issues/18284)
- Primeng 20 showcase still shows rc.1 [#18619](https://github.com/primefaces/primeng/issues/18619)
- docs: svg ‎<mask> tag not closed in Toolbar custom component [#18650](https://github.com/primefaces/primeng/issues/18650)
- p-tableCheckbox gets deselected when it gets disabled [#18624](https://github.com/primefaces/primeng/issues/18624)
- Listbox: Incorrect value in the search field's aria-owns attribute [#18663](https://github.com/primefaces/primeng/issues/18663)
- Galery Issue in examples [#18648](https://github.com/primefaces/primeng/issues/18648)
- Broken link in docs [#18695](https://github.com/primefaces/primeng/issues/18695)
- ID on p-table is not taken into account [#18691](https://github.com/primefaces/primeng/issues/18691)
- Editor doc missing link [#18661](https://github.com/primefaces/primeng/issues/18661)
- p-columnFilter is not kebab-case (Should be p-column-filter or p-columnfilter) [#18659](https://github.com/primefaces/primeng/issues/18659)
- ConfirmDialog: ignored acceptButtonProps [#18618](https://github.com/primefaces/primeng/issues/18618)
- Listbox: Misaligned checkbox in multiselect mode with filter enabled (PrimeNG v20) [#18656](https://github.com/primefaces/primeng/issues/18656)
- TS2344 Type Error in @primeuix/themes with Angular 20 + PrimeNG 20 [#18626](https://github.com/primefaces/primeng/issues/18626)
- Customizing color does no longer work as expected with PrimeNG 20 [#18649](https://github.com/primefaces/primeng/issues/18649)
- Accordion - Content Panel doesn't disappear when collapsed [#18616](https://github.com/primefaces/primeng/issues/18616)

## [20.0.0](https://github.com/primefaces/primeng/tree/20.0.0) (2025-07-16)
[Full Changelog](https://github.com/primefaces/primeng/compare/20.0.-1...20.0.0)

**Fixed bugs:**
- p-autocomplete: Form Submit not working when pressing Enter [#18369](https://github.com/primefaces/primeng/issues/18369)
- Style attribute usage causes CSP error [#18499](https://github.com/primefaces/primeng/issues/18499)
- invalid module imports in buttongroup [#18528](https://github.com/primefaces/primeng/issues/18528)
- Table offsetwidth undefined [#18552](https://github.com/primefaces/primeng/issues/18552)
- DatePicker defaultDate @Input type should allow null (currently only Date) [#18586](https://github.com/primefaces/primeng/issues/18586)
- Autocomplete showClear options does not show clear icon [#18588](https://github.com/primefaces/primeng/issues/18588)
- v20 Menuitem's styleClass does not apply to all menu components [#18598](https://github.com/primefaces/primeng/issues/18598)
- Content Security Policy error (CSP) on components [#17019](https://github.com/primefaces/primeng/issues/17019)
- activeHoverColor is missing in AccordionDesignTokens [#17877](https://github.com/primefaces/primeng/issues/17877)
- v20 Some components don't work with custom prefix in the new version [#18551](https://github.com/primefaces/primeng/issues/18551)
- v20 Chart height property ignores CSS units [#18549](https://github.com/primefaces/primeng/issues/18549)
- PanelMenu has no themen tab [#18530](https://github.com/primefaces/primeng/issues/18530)
- v20 Accordion Functionality Memory Leak [#18546](https://github.com/primefaces/primeng/issues/18546)
- PrimeUIX Error: Prime v20-rc1 [#18557](https://github.com/primefaces/primeng/issues/18557)
- InputNumber in reactive form reset not working [#18555](https://github.com/primefaces/primeng/issues/18555)
- select component in v20 auto direction issue [#18560](https://github.com/primefaces/primeng/issues/18560)
- [v20] SelectButton - Focus & keyboard navigation completely broken [#18596](https://github.com/primefaces/primeng/issues/18596)
- [v20] Splitter - TypeError: this.el.nativeElement is not iterable [#18595](https://github.com/primefaces/primeng/issues/18595)
- v20, p-menubar: autoHide broken [#18594](https://github.com/primefaces/primeng/issues/18594)
- min/max props no longer accepts null values [#18611](https://github.com/primefaces/primeng/issues/18611)

**Implemented New Features and Enhancements:**
- Panel | Migrate to primeuix [#18235](https://github.com/primefaces/primeng/issues/18235)
- Autocomplete - migrate to primeuix [#18251](https://github.com/primefaces/primeng/issues/18251)
- Breadcrumb | Migrate to primeuix [#18287](https://github.com/primefaces/primeng/issues/18287)
- Dock | Migrate to primeuix [#18294](https://github.com/primefaces/primeng/issues/18294)
- OrganizationChart - migrate to primeuix [#18305](https://github.com/primefaces/primeng/issues/18305)
- ContextMenu | Migrate to primeuix [#18306](https://github.com/primefaces/primeng/issues/18306)
- MegaMenu | Migrate to primeuix [#18317](https://github.com/primefaces/primeng/issues/18317)
- TieredMenu | Migrate to primeuix [#18318](https://github.com/primefaces/primeng/issues/18318)
- Steps | Migrate to primeuix [#18327](https://github.com/primefaces/primeng/issues/18327)
- InputMask | Migrate to primeuix [#18333](https://github.com/primefaces/primeng/issues/18333)
- Dialog | Migrate to primeuix [#18334](https://github.com/primefaces/primeng/issues/18334)
- Popover | Migrate to primeuix [#18337](https://github.com/primefaces/primeng/issues/18337)
- ConfirmPopup | Migrate to primeuix [#18338](https://github.com/primefaces/primeng/issues/18338)
- ConfirmDialog | Migrate to primeuix [#18339](https://github.com/primefaces/primeng/issues/18339)
- Message | Migrate to primeuix [#18360](https://github.com/primefaces/primeng/issues/18360)
- Toast | Migrate to primeuix [#18361](https://github.com/primefaces/primeng/issues/18361)
- DynamicDialog | Migrate to primeuix [#18368](https://github.com/primefaces/primeng/issues/18368)
- Tooltip | Migrate to primeuix [#18372](https://github.com/primefaces/primeng/issues/18372)
- Button | Migrate to primeuix [#18384](https://github.com/primefaces/primeng/issues/18384)
- Ripple | Migrate to primeuix [#18392](https://github.com/primefaces/primeng/issues/18392)
- Picklist | Migrate to primeuix [#18401](https://github.com/primefaces/primeng/issues/18401)
- Drawer | Migrate to primeuix [#18402](https://github.com/primefaces/primeng/issues/18402)
- Scroller | Migrate to primeuix [#18403](https://github.com/primefaces/primeng/issues/18403)
- SelectButton | add fluid prop [#18518](https://github.com/primefaces/primeng/issues/18518)
- ToggleButton | add fluid prop [#18519](https://github.com/primefaces/primeng/issues/18519)
- Listbox | add fluid prop [#18520](https://github.com/primefaces/primeng/issues/18520)
- Add defaultColor prop to ColorPicker [#18538](https://github.com/primefaces/primeng/issues/18538)
- Remove unused theme styles from BaseStyle [#18558](https://github.com/primefaces/primeng/issues/18558)

## [19.1.4](https://github.com/primefaces/primeng/tree/19.1.4) (2025-07-20)
[Full Changelog](https://github.com/primefaces/primeng/compare/19.1.3...19.1.4)

**Fixed bugs:**
- Multiselect label's ellipsis doesn't work [#18562](https://github.com/primefaces/primeng/issues/18562)
- Content Security Policy error (CSP) on components [#18613](https://github.com/primefaces/primeng/issues/18613)
- Menubar: submenu's border radius style using wrong token name [#17612](https://github.com/primefaces/primeng/issues/17612)

## [19.1.3](https://github.com/primefaces/primeng/tree/19.1.3) (2025-07-07)
[Full Changelog](https://github.com/primefaces/primeng/compare/19.1.2...19.1.3)

**Fixed bugs:**
- ColorPicker: *.png missing [#13820](https://github.com/primefaces/primeng/issues/13820)
- Accordion Functionality Memory Leak [#18296](https://github.com/primefaces/primeng/issues/18296)
- Memory leak in ConfirmDialog [#18208](https://github.com/primefaces/primeng/issues/18208)
- SelectButton's allowEmpty=false is broken for multiple=false [#18211](https://github.com/primefaces/primeng/issues/18211)
- InputNumber gets touched right after changing a digit before blur happens [#18311](https://github.com/primefaces/primeng/issues/18311)
- Table: redundant role on table, tbody and thead [#18313](https://github.com/primefaces/primeng/issues/18313)
- Regression: Autocomplete selectedItem template now forced into p-chip after PR #18126 [#18289](https://github.com/primefaces/primeng/issues/18289)
- pSortableColumn on th causes a11y errors because applying role [#18280](https://github.com/primefaces/primeng/issues/18280)
- ToggleButton: missing disabled attribute [#18152](https://github.com/primefaces/primeng/issues/18152)
- PrimeNG 19.1.2: p-progressSpinner's stroke is missing [#18347](https://github.com/primefaces/primeng/issues/18347)
- Fix check containerViewChild for undefined in saveColumnWidths 2 [#18332](https://github.com/primefaces/primeng/issues/18332)

## ![LTS](https://www.primefaces.org/wp-content/uploads/2020/01/lts-icon-24.png "PrimeNG LTS") [17.18.20-lts](https://www.npmjs.com/package/primeng/v/17.18.20-lts) (2025-05-27)

**Fixed bugs:**
- Component: Dropdown [Version 17] [\#17373](https://github.com/primefaces/primeng/issues/17373)
- InputNumber gets touched right after changing a digit before blur happens [\#18311](https://github.com/primefaces/primeng/issues/18311)
- filterFields not working in multiSelect [\#17439](https://github.com/primefaces/primeng/issues/17439)

## ![LTS](https://www.primefaces.org/wp-content/uploads/2020/01/lts-icon-24.png "PrimeNG LTS") [18.0.6-lts](https://www.npmjs.com/package/primeng/v/18.0.6-lts) (2025-05-27)

**Fixed bugs:**
- SplitButton - additional options menu - wrong position [#18094](https://github.com/primefaces/primeng/issues/18094)
- pickList not showing sourceHeader and targetHeader [#17536](https://github.com/primefaces/primeng/issues/17536)
- InputNumber with aria-describedby do not work as expected [#17727](https://github.com/primefaces/primeng/issues/17727)
- dataView (onChangeLayout) emitter emits string not DataViewLayoutChangeEvent type [#17952](https://github.com/primefaces/primeng/issues/17952)
- Select: when using selectedItem template if the selected option is 0 then no template is rendered [#17995](https://github.com/primefaces/primeng/issues/17995)
- Stepper triggers form submit [#17988](https://github.com/primefaces/primeng/issues/17988)
- Add aria-disabled and tabindex=-1 to the disabled accordion headers [#17989](https://github.com/primefaces/primeng/issues/17989)
- Table select with ctrl+A is wrong [#17997](https://github.com/primefaces/primeng/issues/17997)
- tooltip is misaligned if it is attached on app component [#17980](https://github.com/primefaces/primeng/issues/17980)
- AutoComplete (multiple) value isn't updated when chip is removed using the keyboard [#17998](https://github.com/primefaces/primeng/issues/17998)
- PickList @Output() events onSourceFilter, onTargetFilter are not emitted when filtering [#18031](https://github.com/primefaces/primeng/issues/18031)
- table: filter icon does not show whether filter is active on column [#18030](https://github.com/primefaces/primeng/issues/18030)
- Table: Frozen columns are overlaping each other when there are 2+ frozen columns on a table [#18036](https://github.com/primefaces/primeng/issues/18036)
- DynamicDialog selects text content when resized [#18033](https://github.com/primefaces/primeng/issues/18033)
- CascadeSelect: clicking a few times causes the component to freeze [#18040](https://github.com/primefaces/primeng/issues/18040)
- v19 MegaMenu:  aria-hidden throws console error [#18060](https://github.com/primefaces/primeng/issues/18060)
- [Tabs] The tabs id is being set the signal reference rather than the signal value [#17436](https://github.com/primefaces/primeng/issues/17436)
- Templates and headers in pick list do not work [#17413](https://github.com/primefaces/primeng/issues/17413)
- Autocomplete: optionDisabled property type mismatch: Documentation vs. Implementation [#17232](https://github.com/primefaces/primeng/issues/17232)
- MenuBar: Unsupported ARIA attribute for role="menuitem" [#16451](https://github.com/primefaces/primeng/issues/16451)
- `SplitButton` broken in `Table` body when screen is less than `960px` wide [#17750](https://github.com/primefaces/primeng/issues/17750)
- p-menu in popup mode does not close on scroll in some cases. [#17782](https://github.com/primefaces/primeng/issues/17782)
- TreeTable RTL: Incorrect margin-left causes misaligned expand icons [#17780](https://github.com/primefaces/primeng/issues/17780)
- SelectButton: Material, Lara & Nora Theme - When disabled selected option is not visible [#17668](https://github.com/primefaces/primeng/issues/17668)
- PickList: Templates for sourceFilter and targetFilter not working [#17575](https://github.com/primefaces/primeng/issues/17575)
- Table is not displayed when using virtualScroll=true and scrollHeight=flex (v18.0.2, v19.0.9) [#17824](https://github.com/primefaces/primeng/issues/17824)
- Support `node.loading` in `togglerIconTemplate` Context [#17851](https://github.com/primefaces/primeng/issues/17851)
- Table: Keyboard navigation broken [#17808](https://github.com/primefaces/primeng/issues/17808)
- TreeSelect filterInputAutoFocus does not work [#17965](https://github.com/primefaces/primeng/issues/17965)
- filterMatchMode not passed from picklist to listbox [#17968](https://github.com/primefaces/primeng/issues/17968)
- Carousel: aria-hidden is set to true for all carousel items [#17975](https://github.com/primefaces/primeng/issues/17975)
- Multiselect: the p-multiselect-option-selected class doesn't apply when item is selected [#17894](https://github.com/primefaces/primeng/issues/17894)
- SelectedItems Template Name in MultiSelect Docs has Incorrect Casing [#17892](https://github.com/primefaces/primeng/issues/17892)
- bug found at p-datepicker [#17613](https://github.com/primefaces/primeng/issues/17613)
- Chips: Removed in V18 [#16390](https://github.com/primefaces/primeng/issues/16390)
- v19 Table Style Bug [#17692](https://github.com/primefaces/primeng/issues/17692)
- [v18 & 19] When put a textarea with autoResize in drawer, the textarea height is set to 0 [#17715](https://github.com/primefaces/primeng/issues/17715)
- Tag Severity acceptable types and default value [#17700](https://github.com/primefaces/primeng/issues/17700)
- MultiSelect is removing previously selected values if select all is checked after search [#18062](https://github.com/primefaces/primeng/issues/18062)
- v19 When use auto-complete with optionValue and multiple, remove is broken [#18088](https://github.com/primefaces/primeng/issues/18088)
- DynamicDialog: ariaLabelledBy is referencing non existent dom node id if "showHeader" is false [#18081](https://github.com/primefaces/primeng/issues/18081)
- p-inputmask does not update "p-filled" class after doing a FormGroup.patchValue() [#17527](https://github.com/primefaces/primeng/issues/17527)
- SelectButton: Cannot deselect any buttons when allowEmpty=false and multiple=true [#17576](https://github.com/primefaces/primeng/issues/17576)
- Calendar: Cannot clear invalid value more than once with keepInvalid=true [#17647](https://github.com/primefaces/primeng/issues/17647)
- Picklist: When there's an active filter target and source are not updated until the filter changes [#17650](https://github.com/primefaces/primeng/issues/17650)
- Bug In input number in version 19 when using properties mode="decimal" and any suffix [#17869](https://github.com/primefaces/primeng/issues/17869)
- MultiSelect & ListBox - virtualScrollOptions for built-in VirtualScroller don't work [#17854](https://github.com/primefaces/primeng/issues/17854)
- selectbutton tracking expression warnings (NG0956) [#17835](https://github.com/primefaces/primeng/issues/17835)
- Component: Table - p-columnFilter of type boolean doesn't show state correctly [#17817](https://github.com/primefaces/primeng/issues/17817)
- Remove deprecation of showHeader in panel [#17763](https://github.com/primefaces/primeng/issues/17763)
- Datepicker not rendering nexticon and previousicon if custom templates are used [#17771](https://github.com/primefaces/primeng/issues/17771)
- Placeholder not displayed in Dropdown when grouping with custom object in PrimeNg v17-19 [#17962](https://github.com/primefaces/primeng/issues/17962)
- [bug] [p-splitButton] infinite loop leading to "Maximum call stack size exceeded" error [#17949](https://github.com/primefaces/primeng/issues/17949)
- Date Format Update Issue in PrimeNG Datepicker [#17616](https://github.com/primefaces/primeng/issues/17616)
- Memory leak in ConfirmDialog [#18208](https://github.com/primefaces/primeng/issues/18208)
- InputNumber gets touched right after changing a digit before blur happens [#18311](https://github.com/primefaces/primeng/issues/18311)
- Accordion Functionality Memory Leak [#18296](https://github.com/primefaces/primeng/issues/18296)
- pSortableColumn on th causes a11y errors because applying role [#18280](https://github.com/primefaces/primeng/issues/18280)
- Fix check containerViewChild for undefined in saveColumnWidths 2 [#18332](https://github.com/primefaces/primeng/issues/18332)

## [19.1.2](https://github.com/primefaces/primeng/tree/19.1.2) (2025-05-01)
[Full Changelog](https://github.com/primefaces/primeng/compare/19.1.1...19.1.2)

**Fixed bugs:**
- Select: selection with mouse not working in 19.1.1 [#18204](https://github.com/primefaces/primeng/issues/18204)
- Error: NG0100 while using pTextarea from primeng 19.1.0 [#18159](https://github.com/primefaces/primeng/issues/18159)

## [19.1.1](https://github.com/primefaces/primeng/tree/19.1.1) (2025-04-30)
[Full Changelog](https://github.com/primefaces/primeng/compare/19.1.0...19.1.1)

**Fixed bugs:**
- MultiSelect | maxSelectedLabels doesn't work with chips [#18201](https://github.com/primefaces/primeng/issues/18201)
- Use mousedown instead of click for outside click listeners [#18190](https://github.com/primefaces/primeng/issues/18190)
- InputNumber error in undefined value (19.1.0) [#18103](https://github.com/primefaces/primeng/issues/18103)
- v19.1.0 is hardwired to buggy "@angular/cdk": "19.2.3" [#18096](https://github.com/primefaces/primeng/issues/18096)
- SplitButton - additional options menu - wrong position [#18094](https://github.com/primefaces/primeng/issues/18094)
- v19 When use auto-complete with optionValue and multiple, remove is broken [#18088](https://github.com/primefaces/primeng/issues/18088)
- Confirmation Dialog: improve types for position property to restrict to authorize postion instead only string [#18085](https://github.com/primefaces/primeng/issues/18085)
- DynamicDialog: ariaLabelledBy is referencing non existent dom node id if "showHeader" is false [#18081](https://github.com/primefaces/primeng/issues/18081)
- Website PrimeNg Fieldset wrong description [#18075](https://github.com/primefaces/primeng/issues/18075)
- Docs: Table VirtualScroll Preload/Lazy texts are duplicated/outdated [#18069](https://github.com/primefaces/primeng/issues/18069)
- MultiSelect is removing previously selected values if select all is checked after search [#18062](https://github.com/primefaces/primeng/issues/18062)
- pTemplate directive documented yet not referenced in example [#18055](https://github.com/primefaces/primeng/issues/18055)
- Missing template documentation for popover [#18032](https://github.com/primefaces/primeng/issues/18032)
- ListBox - List jiggles when scrolling to bottom when virtualScroll is enabled [#18005](https://github.com/primefaces/primeng/issues/18005)
- TableCheckbox: Inputs "inputId" and "name" are not considered [#17977](https://github.com/primefaces/primeng/issues/17977)
- Placeholder not displayed in Dropdown when grouping with custom object in PrimeNg v17-19 [#17962](https://github.com/primefaces/primeng/issues/17962)
- bug p-splitButton infinite loop leading to "Maximum call stack size exceeded" error [#17962](https://github.com/primefaces/primeng/issues/17962)
- Documentation: TableModule Row Expansion Improvements [#17933](https://github.com/primefaces/primeng/issues/17933)
- Issue with MultiSelect Overlay Position in RTL Mode when in dialog [#17896](https://github.com/primefaces/primeng/issues/17896)
- Virtual scroll in listbox conflicts with empty state [#17875](https://github.com/primefaces/primeng/issues/17875)
- Bug In input number in version 19 when using properties mode="decimal" and any suffix [#17869](https://github.com/primefaces/primeng/issues/17869)
- MultiSelect & ListBox - virtualScrollOptions for built-in VirtualScroller don't work [#17854](https://github.com/primefaces/primeng/issues/17854)
- Popover: closeIcon missmatch [#17849](https://github.com/primefaces/primeng/issues/17849)
- selectbutton tracking expression warnings (NG0956) [#17835](https://github.com/primefaces/primeng/issues/17835)
- Input group is not working fine with Ifta Label [#17822](https://github.com/primefaces/primeng/issues/17822)
- Component: Table - p-columnFilter of type boolean doesn't show state correctly [#17817](https://github.com/primefaces/primeng/issues/17817)
- Datepicker not rendering nexticon and previousicon if custom templates are used [#17771](https://github.com/primefaces/primeng/issues/17771)
- Autocomplete v19 - Custom selected item with custom remove icon can not be removed [#17769](https://github.com/primefaces/primeng/issues/17769)
- InputNumber 'style' and 'styleClass' properties not working anymore but still in documentation [#17768](https://github.com/primefaces/primeng/issues/17768)
- Remove deprecation of showHeader in panel [#17763](https://github.com/primefaces/primeng/issues/17763)
- [v18 & 19] When put a textarea with autoResize in drawer, the textarea height is set to 0 [#17715](https://github.com/primefaces/primeng/issues/17715)
- Tag Severity acceptable types and default value [#17700](https://github.com/primefaces/primeng/issues/17700)
- v19 Table Style Bug [#17692](https://github.com/primefaces/primeng/issues/17692)
- Setting filterMatchModeOptions via the global config does not work [#17664](https://github.com/primefaces/primeng/issues/17664)
- Picklist: When there's an active filter target and source are not updated until the filter changes [#17650](https://github.com/primefaces/primeng/issues/17650)
- Calendar: Cannot clear invalid value more than once with keepInvalid=true [#17647](https://github.com/primefaces/primeng/issues/17647)
- Popover: Scoped stylings via dt don't get applied [#17627](https://github.com/primefaces/primeng/issues/17627)
- Date Format Update Issue in PrimeNG Datepicker [#17616](https://github.com/primefaces/primeng/issues/17616)
- DatePicker: documentation for the dropdown design tokens is missing [#17610](https://github.com/primefaces/primeng/issues/17610)
- SelectButton: Cannot deselect any buttons when allowEmpty=false and multiple=true [#17576](https://github.com/primefaces/primeng/issues/17576)
- ConfirmDialog defaultFocus set to accept does not work [#17566](https://github.com/primefaces/primeng/issues/17566)
- p-inputmask does not update "p-filled" class after doing a FormGroup.patchValue() [#17527](https://github.com/primefaces/primeng/issues/17527)
- Picklist filtering does not emit events [#17523](https://github.com/primefaces/primeng/issues/17523)
- Dataview Empty template is ignored [#17467](https://github.com/primefaces/primeng/issues/17467)
- Button loadingicon template fails [#17462](https://github.com/primefaces/primeng/issues/17462)
- PrimeNG documentation Checkbox Examples all do not work on Stackblitz [#17454](https://github.com/primefaces/primeng/issues/17454)
- Selector backward compat for Textarea [#17425](https://github.com/primefaces/primeng/issues/17425)
- API section of https://primeng.org/multiselect shows the same description for maxSelectedLabels and selectionLimit [#17418](https://github.com/primefaces/primeng/issues/17418)
- FileUpload | The error message does not disappear correctly when removing file(s), to match your file limit. [#17300](https://github.com/primefaces/primeng/issues/17300)

## [19.1.0](https://github.com/primefaces/primeng/tree/19.1.0) (2025-04-16)
[Full Changelog](https://github.com/primefaces/primeng/compare/19.0.10...19.1.0)

**Fixed bugs:**
- The password component has an invalid name for the hideicon icon template [#17423](https://github.com/primefaces/primeng/issues/17423)
- PickList: Templates for sourceFilter and targetFilter not working [#17575](https://github.com/primefaces/primeng/issues/17575)
- bug found at p-datepicker [#17613](https://github.com/primefaces/primeng/issues/17613)
- p-menu in popup mode does not close on scroll in some cases. [#17782](https://github.com/primefaces/primeng/issues/17782)
- SelectButton: Material, Lara & Nora Theme - When disabled selected option is not visible [#17668](https://github.com/primefaces/primeng/issues/17668)
- Multiselect: the p-multiselect-option-selected class doesn't apply when item is selected [#17894](https://github.com/primefaces/primeng/issues/17894)
- TreeTable RTL: Incorrect margin-left causes misaligned expand icons [#17780](https://github.com/primefaces/primeng/issues/17780)
- FileUpload: Multiple tabindex Attributes in choose-button [#17969](https://github.com/primefaces/primeng/issues/17969)
- filterMatchMode not passed from picklist to listbox [#17968](https://github.com/primefaces/primeng/issues/17968)
- TreeSelect filterInputAutoFocus does not work [#17965](https://github.com/primefaces/primeng/issues/17965)
- Stepper triggers form submit [#17988](https://github.com/primefaces/primeng/issues/17988)
- Button Directive - Severity reactivity issue [#18018](https://github.com/primefaces/primeng/issues/18018)
- SelectButton unselectable not working as expected [#17821](https://github.com/primefaces/primeng/issues/17821)
- Component: Tiered Menu. Popup layout broken in mobile view [#17155](https://github.com/primefaces/primeng/issues/17155)
- Select: when using selectedItem template if the selected option is 0 then no template is rendered [#17995](https://github.com/primefaces/primeng/issues/17995)
- Table is not displayed when using virtualScroll=true and scrollHeight=flex (v18.0.2, v19.0.9) [#17824](https://github.com/primefaces/primeng/issues/17824)
- DynamicDialog selects text content when resized [#18033](https://github.com/primefaces/primeng/issues/18033)
- CascadeSelect: clicking a few times causes the component to freeze [#18040](https://github.com/primefaces/primeng/issues/18040)
- AutoComplete (multiple) value isn't updated when chip is removed using the keyboard [#17998](https://github.com/primefaces/primeng/issues/17998)
- Table: Keyboard navigation broken [#17808](https://github.com/primefaces/primeng/issues/17808)
- v19 MegaMenu:  aria-hidden throws console error [#18060](https://github.com/primefaces/primeng/issues/18060)
- Textarea omits filled.hover.background token [#17903](https://github.com/primefaces/primeng/issues/17903)
- dataView (onChangeLayout) emitter emits string not DataViewLayoutChangeEvent type [#17952](https://github.com/primefaces/primeng/issues/17952)
- Add missing ng-invalid css rules for alternative component selectors [#17987](https://github.com/primefaces/primeng/issues/17987)
- tooltip is misaligned if it is attached on app component [#17980](https://github.com/primefaces/primeng/issues/17980)
- p-tieredmenu and p-menubar wrong position of nested menu items [#17814](https://github.com/primefaces/primeng/issues/17814)
- `SplitButton` broken in `Table` body when screen is less than `960px` wide [#17750](https://github.com/primefaces/primeng/issues/17750)
- pickList not showing sourceHeader and targetHeader [#17536](https://github.com/primefaces/primeng/issues/17536)
- PickList @Output() events onSourceFilter, onTargetFilter are not emitted when filtering [#18031](https://github.com/primefaces/primeng/issues/18031)
- Table select with ctrl+A is wrong [#17997](https://github.com/primefaces/primeng/issues/17997)
- table: filter icon does not show whether filter is active on column [#18030](https://github.com/primefaces/primeng/issues/18030)
- Table: Frozen columns are overlaping each other when there are 2+ frozen columns on a table [#18036](https://github.com/primefaces/primeng/issues/18036)
- [Tabs] The tabs id is being set the signal reference rather than the signal value [#17436](https://github.com/primefaces/primeng/issues/17436)

**Implemented New Features and Enhancements:**
- Support `node.loading` in `togglerIconTemplate` Context [#17851](https://github.com/primefaces/primeng/issues/17851)
- Create possibility to access disabled state of items in listbox and picklist [#17882](https://github.com/primefaces/primeng/issues/17882)
- ToggleButton | Use host element as button [#17901](https://github.com/primefaces/primeng/issues/17901)
- Add aria-disabled and tabindex=-1 to the disabled accordion headers [#17989](https://github.com/primefaces/primeng/issues/17989)

## ![LTS](https://www.primefaces.org/wp-content/uploads/2020/01/lts-icon-24.png "PrimeNG LTS") [18.0.5-lts](https://www.npmjs.com/package/primeng/v/18.0.5-lts) (2025-03-19)

**Fixed bugs:**
- Calendar: locale am & pm is not work on time picker [\#17932](https://github.com/primefaces/primeng/issues/17932)
- Table - filtertemplate doesn't work. [\#17931](https://github.com/primefaces/primeng/issues/17931)
- MultiSelect - v19, itemcheckboxicon template not being picked up [\#17930](https://github.com/primefaces/primeng/issues/17930)
- Accordion: onOpen and onClose events emit wrong index value [\#17929](https://github.com/primefaces/primeng/issues/17929)
- Multiselect: readonly doesn't disallow clear [\#17928](https://github.com/primefaces/primeng/issues/17928)
- Password: showClear and toggleMask properties together break styles [\#17927](https://github.com/primefaces/primeng/issues/17927)
- InputNumber : Clear Icon outside input [\#17926](https://github.com/primefaces/primeng/issues/17926)
- Design token fieldset.legend.color never used in code [\#17925](https://github.com/primefaces/primeng/issues/17925)
- Scoped Tokens Not Working in Drawer Component [\#17924](https://github.com/primefaces/primeng/issues/17924)
- autocomplete: invalid styles are not displayed [\#17923](https://github.com/primefaces/primeng/issues/17923)
- Tabs: invalid ink bar after data update for generated dynamically [\#17922](https://github.com/primefaces/primeng/issues/17922)
- Multiple Components v19 | ReferenceError: Cannot access 'Splitter' before initialization [\#17921](https://github.com/primefaces/primeng/issues/17921)
- Dialog not visible after quickly hiding and showing again [\#17920](https://github.com/primefaces/primeng/issues/17920)
- dialog component [\#17919](https://github.com/primefaces/primeng/issues/17919)
- Table: Untyped value input [\#17918](https://github.com/primefaces/primeng/issues/17918)
- Picklist: Impossible to search items with space [\#17917](https://github.com/primefaces/primeng/issues/17917)
- Component: AutoComplete - incorrect opacity when disabled [\#17916](https://github.com/primefaces/primeng/issues/17916)
- Tree: No gap between nodes (except root nodes) [\#17915](https://github.com/primefaces/primeng/issues/17915)
- docs: Add ThemeSwitcher to StackBlitz examples [\#17914](https://github.com/primefaces/primeng/issues/17914)
- DatePicker : IftaLabel styles are broken [\#17913](https://github.com/primefaces/primeng/issues/17913)
- Button: Conditional template icon disappears on click [\#17912](https://github.com/primefaces/primeng/issues/17912)
- p-confirmdialog: header template is rendered in dialog content [\#17911](https://github.com/primefaces/primeng/issues/17911)
- onChangeLayout event for DataView is not emitted [\#17910](https://github.com/primefaces/primeng/issues/17910)
- Current selected day value in DatePicker not indicated in Month view [\#17909](https://github.com/primefaces/primeng/issues/17909)
- Datepicker: clear Icon and touchUI styles are broken [\#17908](https://github.com/primefaces/primeng/issues/17908)
- DatePicker: The showClear button is not displayed correctly [\#17907](https://github.com/primefaces/primeng/issues/17907)

## [19.0.10](https://github.com/primefaces/primeng/tree/19.0.10) (2025-03-18)
[Full Changelog](https://github.com/primefaces/primeng/compare/19.0.9...19.0.10)

**Fixed bugs:**
- DatePicker (v19) The showClear button is not displayed correctly [\#17355](https://github.com/primefaces/primeng/issues/17355)
- Datepicker: clear Icon and touchUI styles are broken [\#17842](https://github.com/primefaces/primeng/issues/17842)
- Current selected day value in DatePicker not indicated in Month view [\#17871](https://github.com/primefaces/primeng/issues/17871)
- onChangeLayout event for DataView is not emitted [\#17617](https://github.com/primefaces/primeng/issues/17617)
- p-confirmdialog: header template is rendered in dialog content [\#17881](https://github.com/primefaces/primeng/issues/17881)
- Button: Conditional template icon disappears on click [\#17848](https://github.com/primefaces/primeng/issues/17848)
- DatePicker : IftaLabel styles are broken [\#17841](https://github.com/primefaces/primeng/issues/17841)
- docs: Add ThemeSwitcher to StackBlitz examples [\#17884](https://github.com/primefaces/primeng/issues/17884)
- Tree: No gap between nodes (except root nodes) [\#17681](https://github.com/primefaces/primeng/issues/17681)
- Component: AutoComplete - incorrect opacity when disabled [\#17108](https://github.com/primefaces/primeng/issues/17108)
- Table: Untyped value input [\#17761](https://github.com/primefaces/primeng/issues/17761)
- dialog component [\#17245](https://github.com/primefaces/primeng/issues/17245)
- Dialog not visible after quickly hiding and showing again [\#17301](https://github.com/primefaces/primeng/issues/17301)
- Multiple Components v19 | ReferenceError: Cannot access 'Splitter' before initialization [\#17759](https://github.com/primefaces/primeng/issues/17759)
- Tabs: invalid ink bar after data update for generated dynamically [\#17360](https://github.com/primefaces/primeng/issues/17360)
- autocomplete: invalid styles are not displayed [\#17800](https://github.com/primefaces/primeng/issues/17800)
- Scoped Tokens Not Working in Drawer Component [\#17840](https://github.com/primefaces/primeng/issues/17840)
- Design token fieldset.legend.color never used in code [\#17852](https://github.com/primefaces/primeng/issues/17852)
- InputNumber : Clear Icon outside input [\#17846](https://github.com/primefaces/primeng/issues/17846)
- Password: showClear and toggleMask properties together break styles [\#17844](https://github.com/primefaces/primeng/issues/17844)
- Multiselect: readonly doesn't disallow clear [\#17801](https://github.com/primefaces/primeng/issues/17801)
- Accordion: onOpen and onClose events emit wrong index value [\#17866](https://github.com/primefaces/primeng/issues/17866)
- MultiSelect - v19, itemcheckboxicon template not being picked up [\#17390](https://github.com/primefaces/primeng/issues/17390)
- Table - filtertemplate doesn't work. [\#17775](https://github.com/primefaces/primeng/issues/17775)

## [19.0.9](https://github.com/primefaces/primeng/tree/19.0.9) (2025-02-27)
[Full Changelog](https://github.com/primefaces/primeng/compare/19.0.8...19.0.9)

**Fixed bugs:**
- Table - filtertemplate doesn't work. [\#17775](https://github.com/primefaces/primeng/issues/17775)

## [19.0.8](https://github.com/primefaces/primeng/tree/19.0.8) (2025-02-25)
[Full Changelog](https://github.com/primefaces/primeng/compare/19.0.7...19.0.8)

**Fixed bugs:**

- Progress bar a11y issue [\#17606](https://github.com/primefaces/primeng/issues/17606)
- BaseComponent is causing memory leaks [\#17645](https://github.com/primefaces/primeng/issues/17645)
- MultiSelect filter don't work when the options are created with custom class [\#17530](https://github.com/primefaces/primeng/issues/17530)
- Pressing escape key while modal is open should only close select panel and not the modal [\#17670](https://github.com/primefaces/primeng/issues/17670)
- Calendar: locale am & pm is not work on time picker [\#17653](https://github.com/primefaces/primeng/issues/17653)
- ConfirmDialog: No way to distinguish reject and close button action being fired [\#17512](https://github.com/primefaces/primeng/issues/17512)
- Accordion onOpen and onClose emitter won't trigger any events with the new components for accordion [\#17447](https://github.com/primefaces/primeng/issues/17447)
- Select filter field with bug when using iftalabel [\#17751](https://github.com/primefaces/primeng/issues/17751)
- Wrong default icon on p-messages [\#17757](https://github.com/primefaces/primeng/issues/17757)
- Messages | Icon Only gap issue [\#17648](https://github.com/primefaces/primeng/issues/17648)
- Popover | incostent overlay positioning [\#17614](https://github.com/primefaces/primeng/issues/17614)
- 
## [19.0.7](https://github.com/primefaces/primeng/tree/19.0.7) (2025-02-21)

[Full Changelog](https://github.com/primefaces/primeng/compare/19.0.6...19.0.7)

**Fixed bugs:**

- PrimeNG not working after upgrade to Angular 19.1.7 [\#17730](https://github.com/primefaces/primeng/issues/17730)
- [vite] Internal server error: fn is not a function [\#17716](https://github.com/primefaces/primeng/issues/17716)
- OrderList: The drag and drop functionality not implemented in V18 [\#16633](https://github.com/primefaces/primeng/issues/16633)
- "Select component with filter: ""No results found"" entry should not be enabled or clickable [\#17382](https://github.com/primefaces/primeng/issues/17382)"
- Accessibility and Templating Issues in p-confirmdialog and p-dialog (PrimeNG v19) [\#17404](https://github.com/primefaces/primeng/issues/17404)
- Picklist does not support disabled options [\#17533](https://github.com/primefaces/primeng/issues/17533)
- p-checkbox has invalid markup when required=""false" [\#17528](https://github.com/primefaces/primeng/issues/17528)"
- SpeedDial Buttons Missing type="button" Causes Unintended Form Submission [\#17552](https://github.com/primefaces/primeng/issues/17552)"
- Badge disable does not work correctly [\#17559](https://github.com/primefaces/primeng/issues/17559)
- p-auto-complete behaves differently than p-autocomplete [\#17535](https://github.com/primefaces/primeng/issues/17535)
- PickList - reorder items call scrollInView with incorrect parameters [\#17564](https://github.com/primefaces/primeng/issues/17564)
- Tree: styleClass of nodes is ignored [\#17579](https://github.com/primefaces/primeng/issues/17579)
- Change of pDroppableDisabled property after ngAfterViewInit doesn't change element's behavior [\#17598](https://github.com/primefaces/primeng/issues/17598)
- p-confirmdialog - dismissableMask not working [\#17574](https://github.com/primefaces/primeng/issues/17574)
- Duplicate class attribute in example of DataView [\#17621](https://github.com/primefaces/primeng/issues/17621)
- Docs: Select (previously dropdown) component, loading section wrong code example [\#17626](https://github.com/primefaces/primeng/issues/17626)"
- Updates Loading Icon template reference variable [\#17736](https://github.com/primefaces/primeng/pull/17736)
- Update DataView interface to reflect current configuration [\#17735](https://github.com/primefaces/primeng/pull/17735)
- Multiselect should use all options for selectedOptions not just visible [\#17732](https://github.com/primefaces/primeng/issues/17732)
- Binding [dt] on Select component has no effect [\#17540](https://github.com/primefaces/primeng/issues/17540)
- p-fileUpload selecting file when fileLimit set to undefined causes js errors [\#17721](https://github.com/primefaces/primeng/issues/17721)
- Popover basicdoc.ts uses deprecated *ngFor directive [\#17707](https://github.com/primefaces/primeng/issues/17707)
- DatePicker: Cannot escape header with keyboard [\#17663](https://github.com/primefaces/primeng/issues/17663)
- [v19] showcase for datepicker-sizes-demo has wrong ts [\#17690](https://github.com/primefaces/primeng/issues/17690)

## ![LTS](https://www.primefaces.org/wp-content/uploads/2020/01/lts-icon-24.png "PrimeNG LTS") [18.0.4-lts](https://www.npmjs.com/package/primeng/v/18.0.4-lts) (2025-02-19)

**Fixed bugs:**
- Verification is broken in LTS 18  [\#17711](https://github.com/primefaces/primeng/issues/17711)

## [19.0.6](https://github.com/primefaces/primeng/tree/19.0.6) (2025-02-06)

[Full Changelog](https://github.com/primefaces/primeng/compare/19.0.5...19.0.6)

**Fixed bugs:**

- Update Configuration Documentation [\#17588](https://github.com/primefaces/primeng/issues/17588)
- Missings types for PrimeNGConfig [\#17601](https://github.com/primefaces/primeng/issues/17601)
- Conflict between picklist used inputicon-style and table loading mask [\#17263](https://github.com/primefaces/primeng/issues/17263)
- Terminal component docs suggest non-existent commands [\#17519](https://github.com/primefaces/primeng/issues/17519)
- Global inputVariant setting is ignored in components [\#17595](https://github.com/primefaces/primeng/issues/17595)
- Toast | Severity class not applied to close icon [\#17573](https://github.com/primefaces/primeng/issues/17573)
- Filled material inputs have wrong border radius [\#17594](https://github.com/primefaces/primeng/issues/17594)
- DatePicker | wrong style w/material [\#17590](https://github.com/primefaces/primeng/issues/17590)
- inputVariant type missing in PrimeNG Config Type [\#17578](https://github.com/primefaces/primeng/issues/17578)
- Material Filled Textarea visuals broken [\#17571](https://github.com/primefaces/primeng/issues/17571)
- InputNumber buttons have radius issues [\#17488](https://github.com/primefaces/primeng/issues/17488)
- SelectButton: Option with long label breaks component height [\#16877](https://github.com/primefaces/primeng/issues/16877)
- Table: selectable stripedRows don't get hover background applied [\#17349](https://github.com/primefaces/primeng/issues/17349)
- Icon avatars are not displayed correctly [\#17309](https://github.com/primefaces/primeng/issues/17309)
- The fileupload progressbar in advance mode is not visible [\#17291](https://github.com/primefaces/primeng/issues/17291)
- Checkbox and radio invalid styles are not applied correctly [\#17303](https://github.com/primefaces/primeng/issues/17303)
- Hovered filled text input is not styled according its corresponding design token [\#17277](https://github.com/primefaces/primeng/issues/17277)
- make build scripts cross platform [\#17498](https://github.com/primefaces/primeng/issues/17498)
- Select, MultiSelect: Scoped Style not working [\#17381](https://github.com/primefaces/primeng/issues/17381)
- Datepicker, Multiselect, Message, Toast: Missing aria-labels [\#17449](https://github.com/primefaces/primeng/issues/17449)
- Table: Column Resize broken with sortable columns [\#17458](https://github.com/primefaces/primeng/issues/17458)
- Listbox: Hidden element has focusable content [\#17465](https://github.com/primefaces/primeng/issues/17465)
- PickList: drag n drop not working [\#16578](https://github.com/primefaces/primeng/issues/16578)
- Steplist seperator does not to work with dynamic steps [\#17482](https://github.com/primefaces/primeng/issues/17482)
- p-treeTableCheckbox disabled not working [\#17496](https://github.com/primefaces/primeng/issues/17496)
- DynamicDialog: closeOnEscape doesn't work without autoZIndex [\#17016](https://github.com/primefaces/primeng/issues/17016)
- Showcase, Table: Use TableLazyLoadEvent instead of LazyLoadEvent [\#17515](https://github.com/primefaces/primeng/issues/17515)
- Button | Icon button is not circle [\#17485](https://github.com/primefaces/primeng/issues/17485)
- Table | FrozenColumn is not working [\#17490](https://github.com/primefaces/primeng/issues/17490)
- v19 TabModule throws an error NG0300 [\#17407](https://github.com/primefaces/primeng/issues/17407)
- Missing documentation in Tab component [\#17294](https://github.com/primefaces/primeng/issues/17294)
- Add onNodeDoubleClick event emitter to Tree component [\#17401](https://github.com/primefaces/primeng/issues/17401)
- Datepicker size not working [\#17199](https://github.com/primefaces/primeng/issues/17199)
- Listbox: checkboxes have filled style applied even with global inputStyle and inputVariant set as outlined [\#17230](https://github.com/primefaces/primeng/issues/17230)
- Update DynamicDialog documentation to include inputValues usage [\#17237](https://github.com/primefaces/primeng/issues/17237)
- CalendarModule: problem to order more than 11 months [\#17146](https://github.com/primefaces/primeng/issues/17146)
- InputNumber: Material Theme increment/decrement buttons misaligned; missing semi-colon [\#17256](https://github.com/primefaces/primeng/issues/17256)
- Textarea: hover border style not working because of misplaced semi-colon in CSS [\#17258](https://github.com/primefaces/primeng/issues/17258)
- Tooltip: appendTo not working when targeting elements besides body [\#17243](https://github.com/primefaces/primeng/issues/17243)
- Drawer: Overlay of second drawer appears below first drawer when opened [\#17242](https://github.com/primefaces/primeng/issues/17242)
- TabList: Tabindex of Navigation Buttons (Next/Previous) not set [\#17270](https://github.com/primefaces/primeng/issues/17270)
- dynamicDialog: UI issue with maximizable true [\#17275](https://github.com/primefaces/primeng/issues/17275)
- Card: the subheader property does not display in the template when it is provided [\#17264](https://github.com/primefaces/primeng/issues/17264)
- Theme designer incorrectly formats keys for progress spinner color design tokens [\#17285](https://github.com/primefaces/primeng/issues/17285)
- Multiselect: fails to automatically scroll to the first selected item [\#17321](https://github.com/primefaces/primeng/issues/17321)
- DatePicker fails to show "decade" title [\#17326](https://github.com/primefaces/primeng/issues/17326)
- DatePicker: When it's disabled and click the icon open the calendar [\#17330](https://github.com/primefaces/primeng/issues/17330)
- Table: Header and frozen columns hidden behind scrolled content if table has footer; footer not fixed [\#17339](https://github.com/primefaces/primeng/issues/17339)
- Rating: keyboard navigation is broken [\#17315](https://github.com/primefaces/primeng/issues/17315)
- Wrong DynamicDialog import on stackblitz examples [\#17362](https://github.com/primefaces/primeng/issues/17362)
- Table row group footer is rendered multiple times when using pagination [\#17369](https://github.com/primefaces/primeng/issues/17369)
- p-inputnumber doesn't initialize its value correctly [\#17314](https://github.com/primefaces/primeng/issues/17314)
- Top pagination does not use the paginatorleft or paginatorright templates when using p-table [\#17380](https://github.com/primefaces/primeng/issues/17380)
- PrimeNG v18, p-datePicker with 'range' mode, doesn't work the property 'hideOnDateTimeSelect' [\#17222](https://github.com/primefaces/primeng/issues/17222)
- InputOtp keydown bug for integerOnly [\#17392](https://github.com/primefaces/primeng/issues/17392)
- Improve commit message for development [\#17216](https://github.com/primefaces/primeng/issues/17216)

## [19.0.5](https://github.com/primefaces/primeng/tree/19.0.5) (2025-01-15)

[Full Changelog](https://github.com/primefaces/primeng/compare/19.0.4...19.0.5)

**Fixed bugs:**

- Button icon only regression [\#17338](https://github.com/primefaces/primeng/issues/17338)

## [19.0.4](https://github.com/primefaces/primeng/tree/19.0.4) (2025-01-08)

[Full Changelog](https://github.com/primefaces/primeng/compare/19.0.3...19.0.4)

**Fixed bugs:**

- Button displays nbsp when templating is used. [\#17334](https://github.com/primefaces/primeng/issues/17334)

## [19.0.3](https://github.com/primefaces/primeng/tree/19.0.3) (2025-01-08)

[Full Changelog](https://github.com/primefaces/primeng/compare/19.0.2...19.0.3)

**Implemented New Features and Enhancements:**

- Improve presets' type definitions in Theme [\#17316](https://github.com/primefaces/primeng/issues/17316)

**Fixed bugs:**

- By upgrade from primeng@19.0.1 -> 19.0.2 expand/collapse table stopped working [\#17319](https://github.com/primefaces/primeng/issues/17319)
- Button | height issue in icon only [\#17328](https://github.com/primefaces/primeng/issues/17328)

## [19.0.2](https://github.com/primefaces/primeng/tree/19.0.2) (2024-12-26)

[Full Changelog](https://github.com/primefaces/primeng/compare/19.0.1...19.0.2)

**Fixed bugs:**

- PrimeNG Select Component - Missing Scroll to Selected Item [\#17218](https://github.com/primefaces/primeng/issues/17218)
- Component: DynamicDialog not working with zonejs less application [\#16402](https://github.com/primefaces/primeng/issues/16402)
- Select: Editable Dropdown search not working as expected. [\#17220](https://github.com/primefaces/primeng/issues/17220)
- Listbox: misaligned header components with [filter]="true" [multiple]="true" [checkbox]="true" [\#17189](https://github.com/primefaces/primeng/issues/17189)
- p-menu MenuItem visible flag doesn't work on PrimeNG v18 [\#17204](https://github.com/primefaces/primeng/issues/17204)
- Support for Passing Input Values to DynamicDialog Components [\#17215](https://github.com/primefaces/primeng/issues/17215)
- Component: Dropdown [\#17112](https://github.com/primefaces/primeng/issues/17112)
- Tree: onNodeClick event replaces the inline style of the component child nodes [\#17171](https://github.com/primefaces/primeng/issues/17171)
- On focus in p-inputNumber it marks form dirty even value is unchanged [\#17169](https://github.com/primefaces/primeng/issues/17169)
- Datepicker: invalid template for next button [\#17206](https://github.com/primefaces/primeng/issues/17206)
- ToggleButton: Missing ToggleButtonChangeEvent in component [\#17209](https://github.com/primefaces/primeng/issues/17209)
- v19 DynamicDialog: Rendering problem when displaying Dynamic Dialog content without fix [\#17193](https://github.com/primefaces/primeng/issues/17193)
- Component: P-dropdown has issue while removing items.Scroll is not happening Properly [\#17130](https://github.com/primefaces/primeng/issues/17130)
- Component: Autocomplete emptyMessage not shown [\#17143](https://github.com/primefaces/primeng/issues/17143)
- Component: Tree [\#17132](https://github.com/primefaces/primeng/issues/17132)
- Component: Paginator. "Show All" option in dropdown always displayed first [\#17068](https://github.com/primefaces/primeng/issues/17068)
- p-inputOtp does not paste code sent by SMS, only sets the first digit [\#16373](https://github.com/primefaces/primeng/issues/16373)
- CascadeSelect: Incorrect type for optionGroupChildren in documentation [\#17208](https://github.com/primefaces/primeng/issues/17208)
- rimraf glob error during project setup with pnpm on windows [\#17186](https://github.com/primefaces/primeng/issues/17186)
- Component: RadioButton Material Theme CSS Issue [\#17150](https://github.com/primefaces/primeng/issues/17150)
- Extra apostrophe in breadcrumb component [\#17148](https://github.com/primefaces/primeng/issues/17148)
- ConfirmDialog: icon has wrong size [\#17087](https://github.com/primefaces/primeng/issues/17087)
- Component: Select placeholder lost after value change [\#17110](https://github.com/primefaces/primeng/issues/17110)
- Panel: toggle button is not rounded, missing p-button-rounded class [\#17080](https://github.com/primefaces/primeng/issues/17080)
- Component: ListBox and PickList search is wrong (V18) [\#17103](https://github.com/primefaces/primeng/issues/17103)
- Component: Carousel [\#17141](https://github.com/primefaces/primeng/issues/17141)
- p-popover: Show close icon [\#17176](https://github.com/primefaces/primeng/issues/17176)
- p-table/Aura: Dark Mode header for Frozen + Sorted Column is transparent [\#16940](https://github.com/primefaces/primeng/issues/16940)
- p-table: frozen columns do not properly indicate row hover nor row selections [\#16939](https://github.com/primefaces/primeng/issues/16939)
- Panel | #icons template does not work [\#17192](https://github.com/primefaces/primeng/issues/17192)
- Fluid: wrapper doesn't work for Select [\#17070](https://github.com/primefaces/primeng/issues/17070)
- Dropdown/Select: Marked as dirty immediately, if no placeholder is set [\#17178](https://github.com/primefaces/primeng/issues/17178)
- MultiSelect: pTemplate selectedItems does not work [\#17063](https://github.com/primefaces/primeng/issues/17063)
- FileUpload: Empty template not working [\#17152](https://github.com/primefaces/primeng/issues/17152)

## [19.0.1](https://github.com/primefaces/primeng/tree/19.0.1) (2024-12-19)

[Full Changelog](https://github.com/primefaces/primeng/compare/19.0.0...19.0.1)

**Fixed bugs:**

- DatePicker: Styles not working [\#17129](https://github.com/primefaces/primeng/issues/17129)
- Error when [showButtonBar]="true" is applied to the datepicker component [\#17125](https://github.com/primefaces/primeng/issues/17125)
- Component: Tree Filter Icon incorrect position [\#17121](https://github.com/primefaces/primeng/issues/17121)
- [v19]: TreeSelect missing Styles for IconField and InputIcon [\#17105](https://github.com/primefaces/primeng/issues/17105)
- p-password: @for doesn't work in footer template [\#17055](https://github.com/primefaces/primeng/issues/17055)

## [18.0.2](https://github.com/primefaces/primeng/tree/18.0.2) (2024-12-19)

[Full Changelog](https://github.com/primefaces/primeng/compare/18.0.1...18.0.2)

**Fixed bugs:**

- DatePicker: Styles not working [\#17139](https://github.com/primefaces/primeng/issues/17129)
- Error when [showButtonBar]="true" is applied to the datepicker component [\#17138](https://github.com/primefaces/primeng/issues/17138)
- Component: Tree Filter Icon incorrect position [\#17145](https://github.com/primefaces/primeng/issues/17145)

## [19.0.0](https://github.com/primefaces/primeng/tree/19.0.0) (2024-12-18)

[Full Changelog](https://github.com/primefaces/primeng/compare/19.0.0-rc.1...19.0.0)

**Fixed bugs:**

- Component: Dynamic dialog rendering styles instead of title [\#17005](https://github.com/primefaces/primeng/issues/17005)
- p-confirmDialog: style & styleClass are not being passed to confirm dialog [\#17072](https://github.com/primefaces/primeng/issues/17072)
- Component: Dynamic dialog can't be closed (19.0.0-rc.1) [\#17009](https://github.com/primefaces/primeng/issues/17009)
- ThemeProvider loadCommonTheme always injects undefined nonce [\#17012](https://github.com/primefaces/primeng/issues/17012)
- providePrimeNG csp nonce does not solve all csp issues when "theme" property is defined [\#17048](https://github.com/primefaces/primeng/issues/17048)
- ProvidePrimeng(v19): deprecated APP_INITIALIZER [\#17042](https://github.com/primefaces/primeng/issues/17042)

## [18.0.1](https://github.com/primefaces/primeng/tree/18.0.1) (2024-12-18)

[Full Changelog](https://github.com/primefaces/primeng/compare/18.0.0...18.0.1)

**Fixed bugs:**

- Table: aria-sort not updated when sorting multiple columns [\#17090](https://github.com/primefaces/primeng/issues/17090)
- p-inputMask: clear button UI issues with showClear [\#17085](https://github.com/primefaces/primeng/issues/17085)
- p-table: p-columnFilter set to date errors & drops a deprecation warning [\#17094](https://github.com/primefaces/primeng/issues/17094)
- Component: Table inside Panel [\#16986](https://github.com/primefaces/primeng/issues/16986)
- useStyle: matching document.getElementById(id) when id is undefined could break css injection [\#17091](https://github.com/primefaces/primeng/issues/17091)
- Improve tooltips position and alignment method [\#17084](https://github.com/primefaces/primeng/issues/17084)
- Component: Button "variant" attribute not honored in v18 [\#17078](https://github.com/primefaces/primeng/issues/17078)
- p-input-number: typo in input number component content child incrementbuttonicon [\#17088](https://github.com/primefaces/primeng/issues/17088)
- Chart: canvasProps has no effect [\#13943](https://github.com/primefaces/primeng/issues/13943)
- Inconsistent and (currently) incorrectly documented use of template variables in components. [\#16976](https://github.com/primefaces/primeng/issues/16976)
- Component: Table sortIconTemplate [\#17062](https://github.com/primefaces/primeng/issues/17062)
- v18 Component: Select [\#16998](https://github.com/primefaces/primeng/issues/16998)
- Component: ConfirmDialog p-footer does not replace default buttons (v18.0.0) [\#17000](https://github.com/primefaces/primeng/issues/17000)
- Component: Picklist v18 [\#16983](https://github.com/primefaces/primeng/issues/16983)
- Component Panel: Adding control flow inside ng-template for header is not working anymore [\#16971](https://github.com/primefaces/primeng/issues/16971)
- v18 documentation: StackBliltz option missing from demos [\#17004](https://github.com/primefaces/primeng/issues/17004)
- DynamicDialog: Docs of autoZIndex map not its implementation [\#17014](https://github.com/primefaces/primeng/issues/17014)
- Tabs: scroll buttons should be type=button [\#17071](https://github.com/primefaces/primeng/issues/17071)
- PickList: Select All Moves Only Half of the Items [\#17029](https://github.com/primefaces/primeng/issues/17029)
- BlockUI: Transform blocked input to boolean [\#17074](https://github.com/primefaces/primeng/issues/17074)
- Darkmode: Missmatch between Code and Docs [\#17060](https://github.com/primefaces/primeng/issues/17060)
- Update Contribution Page for v18 [\#17038](https://github.com/primefaces/primeng/issues/17038)
- Panel: Panel Content focusable and announced by assistive technology even when collapsed [\#16972](https://github.com/primefaces/primeng/issues/16972)
- Improve Badge, Chip and Tag structure [\#17011](https://github.com/primefaces/primeng/issues/17011)
- 18.0.0-rc.2 : Table's Column Filter drop-down is cut off when it's length exceeds height of the table [\#16943](https://github.com/primefaces/primeng/issues/16943)
- Theming: Scoped tokens not working [\#17006](https://github.com/primefaces/primeng/issues/17006)
- ToggleButton: Empty Label issue [\#16993](https://github.com/primefaces/primeng/issues/16993)
- Documentation: Theming, Presets wrong link [\#17003](https://github.com/primefaces/primeng/issues/17003)
- Component: DynamicDialog - breakpoints are ignored [\#16968](https://github.com/primefaces/primeng/issues/16968)
- V18 onDestroy in tabview.ts source: throw new Error('Method not implemented.'); [\#16969](https://github.com/primefaces/primeng/issues/16969)
- Showcase | Table of Contents not updating on scroll [\#16985](https://github.com/primefaces/primeng/issues/16985)
- pTooltip: Tooltip Displays Outside Dialog Initially [\#16843](https://github.com/primefaces/primeng/issues/16843)
- TreeTable: Header/Footer columns are misaligned [\#15610](https://github.com/primefaces/primeng/issues/15610)
- OverlayPanel, Popover: Changing the dismissable property after the overlayPanel has already been opened has no effect. [\#15964](https://github.com/primefaces/primeng/issues/15964)

## [18.0.0](https://github.com/primefaces/primeng/tree/18.0.0) (2024-11-06)

[Full Changelog](https://github.com/primefaces/primeng/compare/18.0.0-rc.2...18.0.0)

**Fixed bugs:**

- v18-rc.2 Component: ConfirmationDialog [\#16963](https://github.com/primefaces/primeng/issues/16963)
- Component: Accordion import documentation out of date [\#16961](https://github.com/primefaces/primeng/issues/16961)
- Autocomplete [\#16907](https://github.com/primefaces/primeng/issues/16907)
- Table: Cell/Row edit examples not working [\#16891](https://github.com/primefaces/primeng/issues/16891)
- Component: Password input pPassword meter does not update in v18 beta 2 version [\#16632](https://github.com/primefaces/primeng/issues/16632)
- Drawer: deprecated showCloseIcon needed [\#16848](https://github.com/primefaces/primeng/issues/16848)
- 18.0.0-rc.2: Stepper content duplicated when stepper is in Dialog [\#16936](https://github.com/primefaces/primeng/issues/16936)
- Tree: Missing Drag and Drop Indicator [\#16930](https://github.com/primefaces/primeng/issues/16930)
- Component: Tree Template Not Working (V18 RC2) [\#16934](https://github.com/primefaces/primeng/issues/16934)
- Component: pInputText size attribute (18.0.0-rc.1) [\#16761](https://github.com/primefaces/primeng/issues/16761)
- pInputText & pTextarea | rename "size" property to avoid conflict [\#16949](https://github.com/primefaces/primeng/issues/16949)
- Ripple | Ripple effect remains active when disabled [\#16944](https://github.com/primefaces/primeng/issues/16944)
- Component: toggleswitch [\#16900](https://github.com/primefaces/primeng/issues/16900)
- Showcase: Misaligned Country Flags in Components Showcase [\#16925](https://github.com/primefaces/primeng/issues/16925)
- Showcase | save appState [\#16803](https://github.com/primefaces/primeng/issues/16803)
- Docs: Textarea import typo [\#16928](https://github.com/primefaces/primeng/issues/16928)
- Splitter: vertical mode not working (v18-rc.2) [\#16893](https://github.com/primefaces/primeng/issues/16893)
- Splitter: V18-beta - leaves a gap after resizing [\#16526](https://github.com/primefaces/primeng/issues/16526)
- Splitter: V18-beta - Can't set minSizes [\#16527](https://github.com/primefaces/primeng/issues/16527)
- Autocomplete: dropdown arrow and clear icon overlap [\#16846](https://github.com/primefaces/primeng/issues/16846)
- Component: PickList (18.0.0-rc.1) [\#16762](https://github.com/primefaces/primeng/issues/16762)
- Component: Table — misaligned table-like footer [\#16614](https://github.com/primefaces/primeng/issues/16614)
- Table footer ignores table layout [\#16672](https://github.com/primefaces/primeng/issues/16672)
- Component: select, multiselect, autocomplete [\#16658](https://github.com/primefaces/primeng/issues/16658)
- menu: appendTo values other than body not working correctly in v18 [\#16795](https://github.com/primefaces/primeng/issues/16795)
- Multiselect | Issue with displaying the number of selected items [\#16920](https://github.com/primefaces/primeng/issues/16920)
- Component: p-checkbox no longer has the attribute label in version 18 [\#16707](https://github.com/primefaces/primeng/issues/16707)
- Theme variables undefined if component doesn't use a Primeng component in it's template in v18.rc1 [\#16890](https://github.com/primefaces/primeng/issues/16890)
- providePrimeNG: translation not supported [\#16832](https://github.com/primefaces/primeng/issues/16832)
- Table documentation missing lazy load example [\#16745](https://github.com/primefaces/primeng/issues/16745)
- v18-rc.1 Drawer: visible change DOM of menubar [\#16801](https://github.com/primefaces/primeng/issues/16801)
- Stepper: Missing orientation property [\#16897](https://github.com/primefaces/primeng/issues/16897)
- FloatLabel/Select: Issues when select value is string, then float label is over the Value [\#16856](https://github.com/primefaces/primeng/issues/16856)
- Customers table demo filter problem [\#16746](https://github.com/primefaces/primeng/issues/16746)
- p-sortIcon Selector Not Working in PrimeNG Table [\#16902](https://github.com/primefaces/primeng/issues/16902)
- Component: Button primary focus styling broken, missing semi-colon (v18.0.0-rc.1) [\#16774](https://github.com/primefaces/primeng/issues/16774)
- Component: ConfirmDialog [\#16861](https://github.com/primefaces/primeng/issues/16861)
- Showcase (v18): Table of Contents not updating on scroll. [\#16892](https://github.com/primefaces/primeng/issues/16892)

## [17.18.15](https://github.com/primefaces/primeng/tree/17.18.15) (2024-11-18)

[Full Changelog](https://github.com/primefaces/primeng/compare/17.18.14...17.18.15)

**Fixed bugs:**

- primeng 17.18.14 dependency for tslib moved from dependency to devDependency [\#17117](https://github.com/primefaces/primeng/issues/17117)

## [17.18.14](https://github.com/primefaces/primeng/tree/17.18.14) (2024-11-18)

[Full Changelog](https://github.com/primefaces/primeng/compare/17.18.13...17.18.14)

**Fixed bugs:**

- Documentation for tag using property that is deprecated since v15 [\#16220](https://github.com/primefaces/primeng/issues/16220)
- Component: Dropdown Auto Scroll- UI Issue [\#17039](https://github.com/primefaces/primeng/issues/17039)

## [17.18.13](https://github.com/primefaces/primeng/tree/17.18.13) (2024-11-11)

[Full Changelog](https://github.com/primefaces/primeng/compare/17.18.12...17.18.13)

**Fixed bugs:**

- Stepper linear - stackblitz not working because of wrong file name [\#16967](https://github.com/primefaces/primeng/issues/16967)
- Component: Dropdown virtualScroll filter bug [\#16954](https://github.com/primefaces/primeng/issues/16954)
- Component: Avatar [\#16957](https://github.com/primefaces/primeng/issues/16957)
- Multiselect: When opntionName is not set, getting value in template is failing [\#16651](https://github.com/primefaces/primeng/issues/16651)
- p-tabview closing active first tab opens not the next tab [\#16313](https://github.com/primefaces/primeng/issues/16313)
- Picklist: CTRL+A Does Not Move All Columns When Using Move Icon [\#16260](https://github.com/primefaces/primeng/issues/16260)
- Google Gboard and inputmask control [\#14529](https://github.com/primefaces/primeng/issues/14529)
- Component: Accordion do not reset selected active Tab on new dynamic tab data [\#16634](https://github.com/primefaces/primeng/issues/16634)
- FileUpload: Format file size to accept locale in error message [\#16382](https://github.com/primefaces/primeng/issues/16382)
- Password: Tab navigation not getting focussed on Eye icon in ToggleMask Mode. [\#16555](https://github.com/primefaces/primeng/issues/16555)
- Component: Otp Input Component does not focus next element when TAB is pressed in last input [\#16653](https://github.com/primefaces/primeng/issues/16653)
- MultiSelect: Unable to select remove icon of chips through keyboard [\#16684](https://github.com/primefaces/primeng/issues/16684)
- p-toggleButton trigger "click" event handler when disabled. [\#16744](https://github.com/primefaces/primeng/issues/16744)
- PanelMenu nested subitems no longer get the expanded prop [\#15403](https://github.com/primefaces/primeng/issues/15403)
- Component: AutoComplete with virtual scroll [\#16727](https://github.com/primefaces/primeng/issues/16727)
- Component: MultiSelect with virtual scroll [\#16708](https://github.com/primefaces/primeng/issues/16708)
- Dropdown: does not respect emitEvent false [\#16755](https://github.com/primefaces/primeng/issues/16755)
- Editor: reactive forms setValue does not work while editor formControl is in dialog that is not visible [\#16825](https://github.com/primefaces/primeng/issues/16825)
- Galleria: Next & Previous Buttons role [\#16446](https://github.com/primefaces/primeng/issues/16446)
- Component: Autocomplete with updateOn blur [\#16805](https://github.com/primefaces/primeng/issues/16805)
- Tooltip: aria-describedBy not applied to target [\#16630](https://github.com/primefaces/primeng/issues/16630)
- Component: Calendar [\#16686](https://github.com/primefaces/primeng/issues/16686)
- ToggleButton: Incorrect Property Used in hasOffLabel Getter [\#16916](https://github.com/primefaces/primeng/issues/16916)
- Component: Mutliselect [\#16833](https://github.com/primefaces/primeng/issues/16833)
- InputNumber: Cannot delete character with backspace after inserting Up Arrowhead [\#16607](https://github.com/primefaces/primeng/issues/16607)
- Component: Scroll behaiviour is broken in Scroller [\#16564](https://github.com/primefaces/primeng/issues/16564)
- Component: Table Virtual Scroll does not correctly work with Row Expansion [\#16438](https://github.com/primefaces/primeng/issues/16438)
- PanelMenu: Submenu's not using animations [\#15124](https://github.com/primefaces/primeng/issues/15124)
- Component: PanelMenu: Submenu displays angledownicon when submenu is collapsed [\#16781](https://github.com/primefaces/primeng/issues/16781)
- Component: InputOtp - pasting a too long string doesn't work correctly [\#16777](https://github.com/primefaces/primeng/issues/16777)
- Scrollbar offsets at the initialization of the scroll panel [\#16757](https://github.com/primefaces/primeng/issues/16757)
- Table: Column Resize broken with sortable columns [\#16734](https://github.com/primefaces/primeng/issues/16734)
- Enhancement to Chip Component: Expose secondary click (contextmenu) on a chip [\#16769](https://github.com/primefaces/primeng/issues/16769)
- Distinguish between a drop on the nodes and a drop between the nodes [\#16170](https://github.com/primefaces/primeng/issues/16170)
- p-tree drag and drop breaks with virtualScroll [\#16296](https://github.com/primefaces/primeng/issues/16296)
- Dropdown: Floating placeholder overlapping when value is null or undefined [\#16411](https://github.com/primefaces/primeng/issues/16411)
- Galleria: Next & Previous Buttons role [\#16446](https://github.com/primefaces/primeng/issues/16446)
- p-table & p-columnfilter - Error on console and matchmode not show correctly when using filters [\#16452](https://github.com/primefaces/primeng/issues/16452)
- Tree / TreeSelect: no initial selection of node with empty key [\#16494](https://github.com/primefaces/primeng/issues/16494)
- Picklist: Movebottom Button has wrong aria label [\#16498](https://github.com/primefaces/primeng/issues/16498)
- Primeicons.ts icon missing and wrong icons key [\#16543](https://github.com/primefaces/primeng/issues/16543)
- Component: RadioButton [\#16553](https://github.com/primefaces/primeng/issues/16553)
- SelectedItemGroup: Type should be a generic [\#16561](https://github.com/primefaces/primeng/issues/16561)
- Autocomplete: Do not clear input on Backspace [\#16570](https://github.com/primefaces/primeng/issues/16570)
- InputNumber: InputNumber with horizontal and vertical buttons are not accessible through keyboard.[\#16591](https://github.com/primefaces/primeng/issues/16591)
- Menu closes itself immediately when the menu and its button toggle is inside ShadowDom [\#16298](https://github.com/primefaces/primeng/issues/16298)
- Component: Auto Complete - with Force Selection, selected option is overriding with the matched value [\#16625](https://github.com/primefaces/primeng/issues/16625)
- Component: Carousel accessibility issue [\#16552](https://github.com/primefaces/primeng/issues/16552)
- Component: p-splitButton Issue with plain textual class to the button [\#16731](https://github.com/primefaces/primeng/issues/16731)
- Blocker: unresponsive browser if pressing ESC-key in combination with lots of tooltips or overlay panels [\#16729](https://github.com/primefaces/primeng/issues/16729)
- Component: p-inputNumber [\#16733](https://github.com/primefaces/primeng/issues/16733)

## [17.18.12](https://github.com/primefaces/primeng/tree/17.18.12) (2024-11-13)

[Full Changelog](https://github.com/primefaces/primeng/compare/17.18.11...17.18.12)

**Fixed bugs:**

- Doc: Autocomplete Show Clear Demo not working [\#16568](https://github.com/primefaces/primeng/issues/16568)
- Sidebar: onHide not triggered via programmatic close [\#16507](https://github.com/primefaces/primeng/issues/16507)
- Scroller: Tests are failing after 17.18.11 update [\#16458](https://github.com/primefaces/primeng/issues/16458)
- MultiSelect: touched form property doesn't respect updateOn blur [\#14780](https://github.com/primefaces/primeng/issues/14780)
- Table | Bug on table checkboxes [\#16618](https://github.com/primefaces/primeng/issues/16618)
- Steps | Remove unnecessary spaces [\#16620](https://github.com/primefaces/primeng/issues/16620)
- InputOtp: Paste event not handled in Template and Sample doc [\#16713](https://github.com/primefaces/primeng/issues/16713)
- When using stateStorage for the p-table I always get the following error in the console when the component first loads: [\#15043](https://github.com/primefaces/primeng/issues/15043)
- p-dropdown: selected item is not changing when typing the first character of the items in the list [\#16462](https://github.com/primefaces/primeng/issues/16462)

## [18.0.0-rc.2](https://github.com/primefaces/primeng/tree/18.0.0-rc.2) (2024-10-29)

[Full Changelog](https://github.com/primefaces/primeng/compare/18.0.0-rc.1...18.0.0-rc.2)

**Implemented New Features and Enhancements:**

- Add ImageCompare Component [\#16865](https://github.com/primefaces/primeng/issues/16865)
- RTL Support [\#16793](https://github.com/primefaces/primeng/issues/16793)

**Fixed bugs:**

- MultiSelect v18: Wrong placeholder color - missing p-placeholder class [\#16479](https://github.com/primefaces/primeng/issues/16479)
- Improve CascadeSelect's functionality [\#16884](https://github.com/primefaces/primeng/issues/16884)
- PanelMenu | Hover is not working on child items. [\#16882](https://github.com/primefaces/primeng/issues/16882)
- Focus state visuals does not apply to invalid form components [\#16855](https://github.com/primefaces/primeng/issues/16855)
- Select (v18): overlap between outline and border with invalid state [\#16577](https://github.com/primefaces/primeng/issues/16577)
- Tree | Tree component throws an error when pressing the Enter key: 'Cannot set properties of undefined.' [\#16879](https://github.com/primefaces/primeng/issues/16879)
- Tree: Arrow Up not working [\#16874](https://github.com/primefaces/primeng/issues/16874)
- ERROR TypeError: this.document.head.prepend is not a function in 18.0.0-rc.1 [\#16875](https://github.com/primefaces/primeng/issues/16875)
- DatePicker: Calling focus on non existent selector breaks overlay [\#16872](https://github.com/primefaces/primeng/issues/16872)
- DatePicker: Icons are wrong in RTL mode [\#16873](https://github.com/primefaces/primeng/issues/16873)
- Fileupload | add chooseButtonProps & uploadButtonProps & cancelButtonProps [\#16869](https://github.com/primefaces/primeng/issues/16869)
- v18 - CSS Layers for example with Tailwind CSS fail when appending styles to header and SSR enabled [\#16595](https://github.com/primefaces/primeng/issues/16595)
- Splitter: Totally broken in v18 [\#16770](https://github.com/primefaces/primeng/issues/16770)
- Component: AutoComplete virtualScroll broken (v18.0.0-rc.1) [\#16822](https://github.com/primefaces/primeng/issues/16822)
- Filter button triggers sort [\#16817](https://github.com/primefaces/primeng/issues/16817)
- Accordion - Ripple | unexpected behavior [\#16804](https://github.com/primefaces/primeng/issues/16804)
- Component: FloatLabel, IftaLabel [\#16601](https://github.com/primefaces/primeng/issues/16601)
- Component: FloatLabel and IftaLabel (v18) documentation lacks "Features" tab [\#16797](https://github.com/primefaces/primeng/issues/16797)
- TreeTable (18.0.0-beta.3) - Disclosure triangles are missing [\#16712](https://github.com/primefaces/primeng/issues/16712)
- DatePicker: "Cannot read properties of null" error when clicking on next/previous month button (18.0.0-beta.3) [\#16590](https://github.com/primefaces/primeng/issues/16590)
- CascadeSelect | Set the default value of autoOptionFocus to false [\#16850](https://github.com/primefaces/primeng/issues/16850)
- MultiSelect | Set the default value of autoOptionFocus to false [\#16847](https://github.com/primefaces/primeng/issues/16847)
- Select | Set the default value of autoOptionFocus to false [\#16845](https://github.com/primefaces/primeng/issues/16845)
- p-picklist Filter stop working in v18 beta-3 [\#16622](https://github.com/primefaces/primeng/issues/16622)
- Password: ExpressionChangedAfterItHasBeenCheckedError on ToggleMask [\#16719](https://github.com/primefaces/primeng/issues/16719)
- Panel Menu - wrong class when using routerLink [\#16683](https://github.com/primefaces/primeng/issues/16683)
- Select v18: Checkmark not working [\#16419](https://github.com/primefaces/primeng/issues/16419)
- Menu component templates not rendered v18.0.0-beta.4 [\#16765](https://github.com/primefaces/primeng/issues/16765)
- p-buttonGroup throws console errors when styleClass is applied [\#16559](https://github.com/primefaces/primeng/issues/16559)
- Data filter and sorting issue on v18 table [\#16360](https://github.com/primefaces/primeng/issues/16360)
- DatePicker Component - Error on Month Switch: "Cannot read properties of null (reading 'focus')" [\#16720](https://github.com/primefaces/primeng/issues/16720)
- Component: ConfirmDialog doesn't render buttons (v18.0.0-rc.1) [\#16780](https://github.com/primefaces/primeng/issues/16780)
- Docs: Setting defined custom preset [\#16647](https://github.com/primefaces/primeng/issues/16647)
- Input group with filled input visuals broken in Material Theme [\#16810](https://github.com/primefaces/primeng/issues/16810)
- Better compatability with CSS libraries like Tailwind, Bootstrap [\#16809](https://github.com/primefaces/primeng/issues/16809)
- Docs: "Icon Only" code example [\#16645](https://github.com/primefaces/primeng/issues/16645)
- Component: Textarea, style is not being applied. [\#16678](https://github.com/primefaces/primeng/issues/16678)
- Missleading typo leads to no theme in documentary [\#16763](https://github.com/primefaces/primeng/issues/16763)
- Tab: disabled input is not disabling tab [\#16768](https://github.com/primefaces/primeng/issues/16768)
- Docs: Theming is outdated (PrimeNg 18.0.0-rc.1) [\#16759](https://github.com/primefaces/primeng/issues/16759)
- Typo code example in /showcase/doc/theming/themedoc.ts [\#16695](https://github.com/primefaces/primeng/issues/16695)
- fix(docs): typo in theming#component [\#16643](https://github.com/primefaces/primeng/issues/16643)

## [18.0.0-beta.3](https://github.com/primefaces/primeng/tree/18.0.0-beta.3) (2024-10-16)

[Full Changelog](https://github.com/primefaces/primeng/compare/18.0.0-beta.2...18.0.0-beta.3)

**Breaking Changes:**

- Stepper Rework [\#16445](https://github.com/primefaces/primeng/issues/16445)
- Accordion Rework [\#16470](https://github.com/primefaces/primeng/issues/16470)

**Deprecated:**

- Deprecate TabMenu [\#16441](https://github.com/primefaces/primeng/issues/16441)
- Deprecate AccordionTab [\#16490](https://github.com/primefaces/primeng/issues/16490)

**New Features:**

- New Component | Tabs [\#16437](https://github.com/primefaces/primeng/issues/16437)

**Fixed bugs:**

- TreeTable | Fix loading [\#16416](https://github.com/primefaces/primeng/issues/16416)
- PrimeNG v18 Bug - PanelMenu not working [\#16511](https://github.com/primefaces/primeng/issues/16511)
- Component: Nested DynamicDialog v18.beta1 [\#16413](https://github.com/primefaces/primeng/issues/16413)
- Component: Datepicker v18. Layout after changing month [\#16436](https://github.com/primefaces/primeng/issues/16436)
- PasswordModule UI is different from InputTextModule UI when fields are disabled [\#16393](https://github.com/primefaces/primeng/issues/16393)
- Primeng v18.beta-2 | Firefox - Switching to dark theme doesn't work [\#16471](https://github.com/primefaces/primeng/issues/16471)
- v18 Tabs and TabMenu in same module only generate styles for TabMenu [\#16395](https://github.com/primefaces/primeng/issues/16395)
- PickList v18: The direction of the controls remains upright on narrow screens [\#16481](https://github.com/primefaces/primeng/issues/16481)
- Breadcrumb v18: Nested links when using template [\#16478](https://github.com/primefaces/primeng/issues/16478)
- Select component style issues [\#16485](https://github.com/primefaces/primeng/issues/16485)
- ToggleSwitch v18: Missing hover styles [\#16482](https://github.com/primefaces/primeng/issues/16482)
- TreeSelect v18: TreeNodes missing hover styles [\#16484](https://github.com/primefaces/primeng/issues/16484)
- 'p-buttonGroup' is not a known element in 18.0.0-beta.2 [\#16488](https://github.com/primefaces/primeng/issues/16488)
- 18.0.0-beta2 - ComponentStyles are not exported -> extended Components fail [\#16509](https://github.com/primefaces/primeng/issues/16509)

## [17.18.11](https://github.com/primefaces/primeng/tree/17.18.11) (2024-09-26)

[Full Changelog](https://github.com/primefaces/primeng/compare/17.18.10...17.18.11)

**Fixed bugs:**

- Messages: Messages template does not work if messagemodule is imported alone [\#16253](https://github.com/primefaces/primeng/issues/16253)
- Component: MultiSelect (Property 'ngOnInit' is missing in type 'MultiSelectTemplateDemo) [\#16256](https://github.com/primefaces/primeng/issues/16256)
- Table: Scroller is broken when scrollHeight is flex [\#16246](https://github.com/primefaces/primeng/issues/16246)
- Component: Calendar Year picker [\#14233](https://github.com/primefaces/primeng/issues/14233)
- Steps: aria-expanded is inappropiate and can be misleading [\#16266](https://github.com/primefaces/primeng/issues/16266)
- Table: editable column is broken when disabled temporarily [\#16304](https://github.com/primefaces/primeng/issues/16304)
- Grouping Functionality in p-table Breaks After Pagination Navigation Beyond First Page [\#15192](https://github.com/primefaces/primeng/issues/15192)
- OrganizationChart collapsible property does not propagate [\#16361](https://github.com/primefaces/primeng/issues/16361)
- Component: p-table p-columnFilter p-multiSelect [\#16132](https://github.com/primefaces/primeng/issues/16132)
- ContextMenu, Dock: aria-hidden throws console error [\#16397](https://github.com/primefaces/primeng/issues/16397)
- Autocomplete Clear Icon not shown if value set programatically [\#16410](https://github.com/primefaces/primeng/issues/16410)
- p-tree: Unselectable children is selected when selecting parent [\#16430](https://github.com/primefaces/primeng/issues/16430)
- p-splitter: zero width panel parsed as null [\#16425](https://github.com/primefaces/primeng/issues/16425)
- Component: Metergroup [\#16439](https://github.com/primefaces/primeng/issues/16439)

## [18.0.0-beta.2](https://github.com/primefaces/primeng/tree/18.0.0-beta.2) (2024-09-23)

[Full Changelog](https://github.com/primefaces/primeng/compare/18.0.0-beta.1...18.0.0-beta.2)

**Fixed bugs:**

- Date filter on table v18 [\#16354](https://github.com/primefaces/primeng/issues/16354)
- Fileupload | add fileLabelTemplate [\#16377](https://github.com/primefaces/primeng/issues/16377)
- Cannot find module '@primeuix/styled' from 'node_modules/primeng/fesm2022/primeng-themes.mjs' [\#16353](https://github.com/primefaces/primeng/issues/16353)
- Component: Select [primeng v18] [\#16351](https://github.com/primefaces/primeng/issues/16351)

## [17.18.10](https://github.com/primefaces/primeng/tree/17.18.10) (2024-09-11)

[Full Changelog](https://github.com/primefaces/primeng/compare/17.18.9...17.18.10)

**Fixed bugs:**

- Accessibility: Slider -> Keyboardtrap [\#16324](https://github.com/primefaces/primeng/issues/16324)
- MegaMenu: aria-hidden throws console error [\#16248](https://github.com/primefaces/primeng/issues/16248)
- Icon: Mistake in example documentation code [\#16277](https://github.com/primefaces/primeng/issues/16277)
- p-tree: Lazy loading icon does not show on child items [\#16282](https://github.com/primefaces/primeng/issues/16282)
- Docs: dynamicdialog example import missing, build problem [\#16328](https://github.com/primefaces/primeng/issues/16328)
- Table: Flawed example in paginator documentation [\#16308](https://github.com/primefaces/primeng/issues/16308)
- Editor: the style of the toolbar is missing up when custom modules used [\#16114](https://github.com/primefaces/primeng/issues/16114)
- Tooltip on Dropdown causes Errors [\#16321](https://github.com/primefaces/primeng/issues/16321)
- DynamicDialog | Closing nested dialog makes the underlying dialog scroll back to the top [\#16335](https://github.com/primefaces/primeng/issues/16335)
- Panel component -> toggle from the outside [\#16326](https://github.com/primefaces/primeng/issues/16326)

## [17.18.9](https://github.com/primefaces/primeng/tree/17.18.9) (2024-08-15)

[Full Changelog](https://github.com/primefaces/primeng/compare/17.18.8...17.18.9)

**Fixed bugs:**

- Menu | aria-hidden throws console error [\#16240](https://github.com/primefaces/primeng/issues/16240)
- Table: Cannot set autoSize from ScrollerOptions [\#16209](https://github.com/primefaces/primeng/issues/16209)
- Component: Slider [\#16214](https://github.com/primefaces/primeng/issues/16214)
- Table: breaks after one call to updateStyleElement() [\#16211](https://github.com/primefaces/primeng/issues/16211)
- FileUpload: Never cancels the upload request when I click on the cancel button. [\#15664](https://github.com/primefaces/primeng/issues/15664)
- Menu: console.error when selecting a menu item with keyboard [\#16219](https://github.com/primefaces/primeng/issues/16219)
- p-table triggers lazy loading event twice [\#16182](https://github.com/primefaces/primeng/issues/16182)
- Sidebar: Overlay of Nested Sidebar Blocks Its Own Content [\#16233](https://github.com/primefaces/primeng/issues/16233)
- Autocomplete: Error when deleting input text if virtualscroll is enabled [\#16227](https://github.com/primefaces/primeng/issues/16227)

## [17.18.8](https://github.com/primefaces/primeng/tree/17.18.8) (2024-08-08)

[Full Changelog](https://github.com/primefaces/primeng/compare/17.18.7...17.18.8)

**Fixed bugs:**

- Menubar: Clicking menuitems outputs error in console [\#16201](https://github.com/primefaces/primeng/issues/16201)
- Component: Table may have Trusted Types incompatibilities from .innerHTML assignment [\#16153](https://github.com/primefaces/primeng/issues/16153)
- P-autocomplete after second click doesn't show dropdown [\#15281](https://github.com/primefaces/primeng/issues/15281)
- AutoComplete: Cannot intercept enter key [\#16160](https://github.com/primefaces/primeng/issues/16160)
- Table: when scrollHeight is set to 'flex', on the first load, the table height is not fitting parent [\#16165](https://github.com/primefaces/primeng/issues/16165)
- Calendar: panelStyle width and min width overridden when appendTo is used [\#16176](https://github.com/primefaces/primeng/issues/16176)
- ColumnFilter: Template names are wrong [\#16180](https://github.com/primefaces/primeng/issues/16180)
- ListBox component accessibility issues [\#16152](https://github.com/primefaces/primeng/issues/16152)
- Tree: Accessibility issues [\#16156](https://github.com/primefaces/primeng/issues/16156)
- Component: colorPicker - inline=true property doesn't set the appropriate color [\#16169](https://github.com/primefaces/primeng/issues/16169)
- Accessibility: Tree not selectable via Keyboard after second dialog opening [\#16191](https://github.com/primefaces/primeng/issues/16191)
- ColorPicker: click on label does not open the color picker in docs [\#16193](https://github.com/primefaces/primeng/issues/16193)

## [17.18.7](https://github.com/primefaces/primeng/tree/17.18.7) (2024-08-01)

[Full Changelog](https://github.com/primefaces/primeng/compare/17.18.6...17.18.7)

**Fixed bugs:**

- tabmenu: emits change event twice when an item is clicked [\#16123](https://github.com/primefaces/primeng/issues/16123)
- Table: Frozen columns are displaced [\#15852](https://github.com/primefaces/primeng/issues/15852)
- Password: Tooltip with tooltipEvent='focus' is never displayed [\#16106](https://github.com/primefaces/primeng/issues/16106)
- p-datepicker-current-day is not applied to the selected day [\#15969](https://github.com/primefaces/primeng/issues/15969)
- TabView: Demo code for TabViewDynamic is wrong [\#16148](https://github.com/primefaces/primeng/issues/16148)
- Component: TabView [\#16076](https://github.com/primefaces/primeng/issues/16076)
- Dialog: Material Design close button regression [\#14916](https://github.com/primefaces/primeng/issues/14916)
- Breadcrumb | Disabled breadcrumbs should have 'aria-disabled' [\#16125](https://github.com/primefaces/primeng/issues/16125)
- Table> double call to (onLazyLoad) event [\#16070](https://github.com/primefaces/primeng/issues/16070)
- pBadge | Add missing badgeStyle & badgeStyleClass to directive [\#16133](https://github.com/primefaces/primeng/issues/16133)
- Breadcrumb | 'tabindex' property not working [\#16139](https://github.com/primefaces/primeng/issues/16139)
- Menubar: autoDisplay and autoHide broken [\#13512](https://github.com/primefaces/primeng/issues/13512)

## [17.18.6](https://github.com/primefaces/primeng/tree/17.18.6) (2024-07-25)

[Full Changelog](https://github.com/primefaces/primeng/compare/17.18.5...17.18.6)

**Fixed bugs:**

- TreeTable: Resizing one column resizes other columns as well [\#15876](https://github.com/primefaces/primeng/issues/15876)
- TabMenu doesn't scroll to active item when it's set programatically [\#15973](https://github.com/primefaces/primeng/issues/15973)
- Dropdown: onBlur event is emitted when the user clicks the dropdown arrow [\#15800](https://github.com/primefaces/primeng/issues/15800)
- Button | Add focus() method [\#16064](https://github.com/primefaces/primeng/issues/16064)
- Menu: Popup menu cannot be opened on a different target when it is already opened [\#16066](https://github.com/primefaces/primeng/issues/16066)
- TieredMenu: Submenus in popup do not appear on hover. [\#13861](https://github.com/primefaces/primeng/issues/13861)
- Breadcrumb | HomeBreadcrumb can still receive focus from the keyboard even when it is disabled [\#16079](https://github.com/primefaces/primeng/issues/16079)
- Pull Request: all PRs are failing to npm run format:check [\#16086](https://github.com/primefaces/primeng/issues/16086)
- Autocomplete: with virtual scroll and item selected, it doesn't show items in dropdown and doesn't keep the selected item position when scrolling [\#16063](https://github.com/primefaces/primeng/issues/16063)

## [17.18.5](https://github.com/primefaces/primeng/tree/17.18.5) (2024-07-18)

[Full Changelog](https://github.com/primefaces/primeng/compare/17.18.4...17.18.5)

**Fixed bugs:**

- InputNumberModule: Variant "filled" is not applied [\#15885](https://github.com/primefaces/primeng/issues/15885)
- Issue with ListBox and style since 17.18.4 [\#16051](https://github.com/primefaces/primeng/issues/16051)
- MultiSelect - showToggleAll not working as expected [\#16039](https://github.com/primefaces/primeng/issues/16039)
- Dropdown: Focus lost after using tab to select dropdown item [\#15335](https://github.com/primefaces/primeng/issues/15335)
- Tree: inputText in Template mode does not respond to a space key [\#16055](https://github.com/primefaces/primeng/issues/16055)
- pFocusTrap: "aria-hidden-focus" accessibility rule violation [\#16042](https://github.com/primefaces/primeng/issues/16042)
- Toast: Documentation examples are not working properly [\#16025](https://github.com/primefaces/primeng/issues/16025)

## [17.18.4](https://github.com/primefaces/primeng/tree/17.18.4) (2024-07-11)

[Full Changelog](https://github.com/primefaces/primeng/compare/17.18.3...17.18.4)

**Fixed bugs:**

- Inline style not compliant with strict CSP [\#15998](https://github.com/primefaces/primeng/issues/15998)
- Cascade Select clicking a few times causes the component to freeze [\#15869](https://github.com/primefaces/primeng/issues/15869)
- listbox filter is not working if options is bind to a string array [\#14454](https://github.com/primefaces/primeng/issues/14454)
- AutoComplete: Increased drop-down height on first search when using virtual scroll [\#15647](https://github.com/primefaces/primeng/issues/15647)
- Component: picklist scrolls to top [\#15861](https://github.com/primefaces/primeng/issues/15861)
- KeyFilter: No longer working on chips component [\#15531](https://github.com/primefaces/primeng/issues/15531)
- Component: Dropdown Accessibility [\#15155](https://github.com/primefaces/primeng/issues/15155)
- Dropdown: Placeholder magic cannot be disabled [\#15974](https://github.com/primefaces/primeng/issues/15974)
- p-dialog focusOnShow="true" Maximum call stack size exceeded [\#15978](https://github.com/primefaces/primeng/issues/15978)
- Tabview: forward/backward buttons not showing up when dynamic tab panels overflow [\#15680](https://github.com/primefaces/primeng/issues/15680)
- ButtonComponent: routerLink accessible even when button is disabled [\#15946](https://github.com/primefaces/primeng/issues/15946)
- Component: p-tree (selection) [\#15761](https://github.com/primefaces/primeng/issues/15761)
- Dialog: Focus to input element set before transition ends [\#15749](https://github.com/primefaces/primeng/issues/15749)
- Custom sort in table not working [\#15550](https://github.com/primefaces/primeng/issues/15550)
- Dialog | strict CSP error [\#15999](https://github.com/primefaces/primeng/issues/15999)
- Dynamic Dialog: CSP Errors [\#15995](https://github.com/primefaces/primeng/issues/15995)
- p-image: Fix inline style not compliant with Strict CSP policy [\#15993](https://github.com/primefaces/primeng/issues/15993)
- CSP errors [\#15965](https://github.com/primefaces/primeng/issues/15965)

## [17.18.3](https://github.com/primefaces/primeng/tree/17.18.3) (2024-07-04)

[Full Changelog](https://github.com/primefaces/primeng/compare/17.18.2...17.18.3)

**Fixed bugs:**

- Splitter | Overflow issue [\#15959](https://github.com/primefaces/primeng/issues/15959)
- Component: Multiselect - Provide removetokenicon hiding in case option is disabled (reopen) [\#15624](https://github.com/primefaces/primeng/issues/15624)
- Table | Multiple Selection with dataKey shows wrong selected row count upon CTRL+A [\#15903](https://github.com/primefaces/primeng/issues/15903)
- Button Tooltip shows up after Dialog opens [\#15933](https://github.com/primefaces/primeng/issues/15933)
- p-splitter: minSizes not working as expected [\#15943](https://github.com/primefaces/primeng/issues/15943)
- p-splitter: Resize not working when iFrames are used in panels [\#15942](https://github.com/primefaces/primeng/issues/15942)
- Component: InputNumber - Control update on strategy is ignored [\#12831](https://github.com/primefaces/primeng/issues/12831)
- Component: InputNumber unneeded update model on blur [\#15799](https://github.com/primefaces/primeng/issues/15799)
- p-multiselect: MultiSelectChangeEvent wrong select value [\#15954](https://github.com/primefaces/primeng/issues/15954)
- Content-Security-Policy 'nonce' not working for some elements [\#15911](https://github.com/primefaces/primeng/issues/15911)
- Component: Editor - Upgrade Quill to 2.0 [\#14721](https://github.com/primefaces/primeng/issues/14721)
- Accessibility: Selection in MultiSelect is not accessible for screenreader [\#15930](https://github.com/primefaces/primeng/issues/15930)
- Message: New severity not reflected in styles [\#15534](https://github.com/primefaces/primeng/issues/15534)
- Component: Message - Theme: Aura light and dark variants [\#15881](https://github.com/primefaces/primeng/issues/15881)

## [17.18.2](https://github.com/primefaces/primeng/tree/17.18.2) (2024-06-27)

[Full Changelog](https://github.com/primefaces/primeng/compare/17.17.0...17.18.2)

**Fixed bugs:**

- TabMenu: Highlight does not update when selecting routerLink to unloaded module [\#15012](https://github.com/primefaces/primeng/issues/15012)
- p-dropdown: p-dropdown-open style is missing from dropdown [\#15762](https://github.com/primefaces/primeng/issues/15762)
- Closing nested dialog removes CSS class still needed for parent dialog [\#15779](https://github.com/primefaces/primeng/issues/15779)
- Component: Accordion [\#15851](https://github.com/primefaces/primeng/issues/15851)
- Accessibility: Buttons within an Accordion header template can't be activated via Keyboard [\#15871](https://github.com/primefaces/primeng/issues/15871)
- Menu: Alignment does not work for SVG path [\#15877](https://github.com/primefaces/primeng/issues/15877)
- Tree hierarchy [\#15886](https://github.com/primefaces/primeng/issues/15886)
- Accessibility: Buttons within a Tree component can't be activated via Keyboard [\#15889](https://github.com/primefaces/primeng/issues/15889)
- Dynamic Dialog Errors If No Focusable Element (Maximum call stack size exceeded) [\#15894](https://github.com/primefaces/primeng/issues/15894)
- Component p-listbox triggers onChange multiple times [\#15873](https://github.com/primefaces/primeng/issues/15873)
- Table | Multiple Selection with dataKey shows wrong selected row count upon CTRL+A [\#15903](https://github.com/primefaces/primeng/issues/15903)
- PrimeNG Button Link stackblitz not working [\#15902](https://github.com/primefaces/primeng/issues/15902)
- Doc: Steps close menu [\#14259](https://github.com/primefaces/primeng/issues/14259)
- Component: Button -> pButton [\#15862](https://github.com/primefaces/primeng/issues/15862)
- Password: When disabled allows to edit on focus tab [\#15905](https://github.com/primefaces/primeng/issues/15905)

## [17.18.1](https://github.com/primefaces/primeng/tree/17.18.1) (2024-06-13)

[Full Changelog](https://github.com/primefaces/primeng/compare/17.17.0...17.18.1)

**Fixed bugs:**

- Accessibility: Buttons within an accordion header template (keyboard accessibility) [\#15837](https://github.com/primefaces/primeng/issues/15837)
- Accessibility: Tree inside an Accordion (arrow navigation) [\#15830](https://github.com/primefaces/primeng/issues/15830)
- Accessibility within Tree Component [\#15828](https://github.com/primefaces/primeng/issues/15828)
- pTree: right click on treenode chevron down [\#15714](https://github.com/primefaces/primeng/issues/15714)
- Component: Button: Opacity is applied twice on disabled state --> wrong opacity [\#15651](https://github.com/primefaces/primeng/issues/15651)
- Calendar: Range selection mode should use start date as default date when end date isn't set [\#15818](https://github.com/primefaces/primeng/issues/15818)
- Menu: Keyboard navigation broken when using custom template [\#15794](https://github.com/primefaces/primeng/issues/15794)
- pTemplate not working for p-menu alone [\#15781](https://github.com/primefaces/primeng/issues/15781)
- OrderList: Unable to insert space into input component [\#15326](https://github.com/primefaces/primeng/issues/15326)
- Component: Table (Advanced Filter) [\#15778](https://github.com/primefaces/primeng/issues/15778)
- Component: PrimeNG Slider with range values not working properly [\#15404](https://github.com/primefaces/primeng/issues/15404)
- Dropdown: when using selectedItem template if the selected option is 0 then no template is rendered [\#15366](https://github.com/primefaces/primeng/issues/15366)
- P-Splitter: Does not respect minSizes array after upgrading to 17.16.1 [\#15637](https://github.com/primefaces/primeng/issues/15637)
- AutoComplete: Broken since PrimeNG 17.15.0 due to the new optionValue support [\#15393](https://github.com/primefaces/primeng/issues/15393)
- Fix broken unit tests [\#15787](https://github.com/primefaces/primeng/issues/15787)
- Component: p-multiSelectItem - breaking regression [\#15784](https://github.com/primefaces/primeng/issues/15784)
- InputNumber - MinFractionDigits and MaxFractionDigits no longer respect a value of 0 [\#15772](https://github.com/primefaces/primeng/issues/15772)
- Button: Using Icon + LoadingIcon removes common class [\#15736](https://github.com/primefaces/primeng/issues/15736)
- Table filter: templating filter as Calendar with selectionMode range throws error [\#15576](https://github.com/primefaces/primeng/issues/15576)

## [17.18.0](https://github.com/primefaces/primeng/tree/17.18.0) (2024-05-30)

[Full Changelog](https://github.com/primefaces/primeng/compare/17.17.0...17.18.0)

**Implemented New Features and Enhancements:**

- Support for Angular 18 [\#15661](https://github.com/primefaces/primeng/issues/15661)
- SplitButton: send events regarding TieredMenu [\#15758](https://github.com/primefaces/primeng/issues/15758)
- Split button: tooltip for the items [\#15581](https://github.com/primefaces/primeng/issues/15581)
- Calendar - add option to change step size in yearpicker [\#15634](https://github.com/primefaces/primeng/issues/15634)
- Old prettier version that does not support new control-flow syntax [\#15653](https://github.com/primefaces/primeng/issues/15653)

**Fixed bugs:**

- TieredMenu:Tooltip property does not work on MenuItem [\#15536](https://github.com/primefaces/primeng/issues/15536)
- Primeng Table: Clear the filters which are not applied when filter menu closed by clicking outside the menu [\#15557](https://github.com/primefaces/primeng/issues/15557)
- Chips: ARIA/Keyboard navigation trigger itemClick event with 'Space' key missing [\#15611](https://github.com/primefaces/primeng/issues/15611)
- Backspace event not working in Input Otp component (Mobile / Android) [\#15613](https://github.com/primefaces/primeng/issues/15613)
- pTemplate not working for p-toolbar alone [\#15608](https://github.com/primefaces/primeng/issues/15608)
- Table: Column Toggle example does not restore original column order [\#15194](https://github.com/primefaces/primeng/issues/15194)
- Component: Dialog in 'headless' mode can not be focused [\#15496](https://github.com/primefaces/primeng/issues/15496)
- p-multiSelect: onRemove event not getting emitted [\#15118](https://github.com/primefaces/primeng/issues/15118)
- Table: Reorderable column false still gives cursor move [\#15656](https://github.com/primefaces/primeng/issues/15656)
- Component: selectButton [\#15278](https://github.com/primefaces/primeng/issues/15278)
- Tooltip: Tooltip broken when used in a custom component [\#15648](https://github.com/primefaces/primeng/issues/15648)
- InputNumber Component: Default value for minFractionDigits is not correct when value explicitly set to null [\#15346](https://github.com/primefaces/primeng/issues/15346)
- Accordion: updateActiveIndex does not actually update _activeIndex [\#15674](https://github.com/primefaces/primeng/issues/15674)
- Calendar datepicker covers input component when there is 6 week displayed on. [\#15238](https://github.com/primefaces/primeng/issues/15238)
- Autocomplete: Showing empty overlay when has no suggestions and showEmptyMessage is false [\#15344](https://github.com/primefaces/primeng/issues/15344)
- PasswordDirective: Loss PrimeNGConfig in constructor [\#15727](https://github.com/primefaces/primeng/issues/15727)
- FileUpload: Improve styling for mobile and not image files preview [\#15730](https://github.com/primefaces/primeng/issues/15730)
- InputMask: Paste function runs on disabled mode [\#15732](https://github.com/primefaces/primeng/issues/15732)
- Slider: Change range slider by keys does not trigger the onSlideEnd event [\#15107](https://github.com/primefaces/primeng/issues/15107)
- p-calendar preventing calendar automatic closing with hideOnDateTimeSelect="false" not working for selectionMode="range" [\#14989](https://github.com/primefaces/primeng/issues/14989)
- Checkbox: Checkbox multiselect doesn't work with reactive form and formcontrol [\#15265](https://github.com/primefaces/primeng/issues/15265)
- PickList Component: Fix unit test [\#15724](https://github.com/primefaces/primeng/issues/15724)
- Context Menu: Fix Unit Tests [\#15607](https://github.com/primefaces/primeng/issues/15607)
- Editor Component: fix unit test [\#15645](https://github.com/primefaces/primeng/issues/15645)
- FileUpload: Fix unit tests [\#15596](https://github.com/primefaces/primeng/issues/15596)
- MultiSelect Unit Test Fix [\#15578](https://github.com/primefaces/primeng/issues/15578)
- Input text area: fix broken unit test and expand test coverage [\#15605](https://github.com/primefaces/primeng/issues/15605)

## [17.17.0](https://github.com/primefaces/primeng/tree/17.17.0) (2024-05-16)

[Full Changelog](https://github.com/primefaces/primeng/compare/17.16.1...17.17.0)

**Implemented New Features and Enhancements:**

- PrimeNGConfig | Add csp [\#15560](https://github.com/primefaces/primeng/issues/15560)
- TreeSelect: ng-touched not working & add onFocus, onBlur events [\#15537](https://github.com/primefaces/primeng/issues/15537)
- TreeSelect | lazy support [\#15579](https://github.com/primefaces/primeng/issues/15579)

**Fixed bugs:**

- Table: Numeric Filter [\#15512](https://github.com/primefaces/primeng/issues/15512)
- Table's select all checkbox shouldn't select the checkbox which are disabled [\#15338](https://github.com/primefaces/primeng/issues/15338)
- InputNumber: Selection lost when not selecting all content from left to right when prefix is enabled on the left. [\#15293](https://github.com/primefaces/primeng/issues/15293)
- Button/p-button and tooltip: Doesn't work correctly [\#15390](https://github.com/primefaces/primeng/issues/15390)
- Button Directive | label input type mismatch [\#15590](https://github.com/primefaces/primeng/issues/15590)
- Tooltip: Uncaught TypeError: Cannot read properties of null (reading 'style') [\#15518](https://github.com/primefaces/primeng/issues/15518)
- Tooltip | Tooltip is out of position after dialog opens [\#15529](https://github.com/primefaces/primeng/issues/15529)
- TreeSelect: Panel does not hide on selected item [\#15539](https://github.com/primefaces/primeng/issues/15539)
- Button | Remove wrapper span elements from icon templates [\#15582](https://github.com/primefaces/primeng/issues/15582)
- InputOtp: Paste function works when readonly set to true [\#15567](https://github.com/primefaces/primeng/issues/15567)
- p-tree: Node which is not selectable shouldn't have focus [\#14822](https://github.com/primefaces/primeng/issues/14822)
- Skeleton size property is no longer a string accepting rem values but instead expects shapes [\#15535](https://github.com/primefaces/primeng/issues/15535)
- Dropdown: attr.id not applied to input element when editable: true [\#15542](https://github.com/primefaces/primeng/issues/15542)
- Tooltip visual issue in 17.16.1 [\#15545](https://github.com/primefaces/primeng/issues/15545)
- Keyboard Trap within Galleria component [\#15546](https://github.com/primefaces/primeng/issues/15546)
- AutoFocus | doesn't work in dialog [\#15524](https://github.com/primefaces/primeng/issues/15524)
- Dialog | tabbing order is broken because of pFocusTrap [\#15482](https://github.com/primefaces/primeng/issues/15482)
- Autocomplete Component: Fix unit test [\#15554](https://github.com/primefaces/primeng/issues/15554)
- Orderlist Unit Test Fix [\#15571](https://github.com/primefaces/primeng/issues/15571)
- InputSwitch Component: Fix unit test [\#15573](https://github.com/primefaces/primeng/issues/15573)
- Autocomplete broken unit tests [\#15596](https://github.com/primefaces/primeng/issues/15596)
- Listbox unit test fix [\#15564](https://github.com/primefaces/primeng/issues/15564)
- Rating: Fix broken unit tests [\#15522](https://github.com/primefaces/primeng/issues/15522)
- Dialog: Fix broken unit test [\#15526](https://github.com/primefaces/primeng/issues/15526)
- Autocomplete Component: Fix unit test [\#15554](https://github.com/primefaces/primeng/issues/15554)
- Dropdown: Fix unit test [\#15511](https://github.com/primefaces/primeng/issues/15511)

## [17.16.1](https://github.com/primefaces/primeng/tree/17.16.1) (2024-05-09)

[Full Changelog](https://github.com/primefaces/primeng/compare/17.16.0...17.16.1)

**Enhancements:**

- Calendar: Add additional keyboard support [\#14995](https://github.com/primefaces/primeng/issues/14995)
- Fileupload | template enhancement [\#15435](https://github.com/primefaces/primeng/issues/15435)
- Badge | Add contrast severity styles [\#15504](https://github.com/primefaces/primeng/issues/15504)
- Tag, Badge, Toast, Message | Add contrast and secondary severity options. [\#15470](https://github.com/primefaces/primeng/issues/15470)
- ColumnFilter | Add onShow & onHide events [\#15462](https://github.com/primefaces/primeng/issues/15462)

**Fixed bugs:**

- Tooltip | Tooltip-option tooltipEvent="focus" does not work on p-button [\#15472](https://github.com/primefaces/primeng/issues/15472)
- Tooltip | Tooltip is out of position after dialog opens [\#15485](https://github.com/primefaces/primeng/issues/15485)
- Colourpicker: fix broken unit test [\#15501](https://github.com/primefaces/primeng/issues/15501)
- Dropdown head is empty if no value is provided [\#14954](https://github.com/primefaces/primeng/issues/14954)
- inputNumber with numeric prefix is not working as expected [\#15311](https://github.com/primefaces/primeng/issues/15311)
- Component: Nested dialog keyboard navigation not working [\#15370](https://github.com/primefaces/primeng/issues/15370)
- Table | the 'not equal' filter is applied immediately after being selected [\#15283](https://github.com/primefaces/primeng/issues/15283)
- Missing icons in the import PrimeIcons from primeng/api [\#15454](https://github.com/primefaces/primeng/issues/15454)
- Dropdown: Invalid abstract role 'section' in p-dropdown-items-wrapper [\#15339](https://github.com/primefaces/primeng/issues/15339)
- SplitButton: menu item is using 'aria-level' attribute incorrectly [\#15130](https://github.com/primefaces/primeng/issues/15130)
- DataView rowsPerPageOption not working [\#15455](https://github.com/primefaces/primeng/issues/15455)
- Component: PickList element selection problem after filtering with ScrollBar [\#15011](https://github.com/primefaces/primeng/issues/15011)
- TieredMenu: Items are not read by NVDA on hover [\#15187](https://github.com/primefaces/primeng/issues/15187)
- OrderList: documentation doesn't indicate it needs @angular/cdk [\#15480](https://github.com/primefaces/primeng/issues/15480)
- InputOtp: paste (ctrl/ cmd + V) not work in integer-only [\#15483](https://github.com/primefaces/primeng/issues/15483)
- Calendar component: date input value is removed when a date before mindDate is entered [\#15487](https://github.com/primefaces/primeng/issues/15487)
- InputSwitch | Accessibility issue changing the inputswitch status with keyboard [\#15490](https://github.com/primefaces/primeng/issues/15490)
- Fix message and messages component unit test [\#15492](https://github.com/primefaces/primeng/issues/15492)

## [17.16.0](https://github.com/primefaces/primeng/tree/17.16.0) (2024-05-03)

[Full Changelog](https://github.com/primefaces/primeng/compare/17.15.0...17.16.0)

**Implemented New Features and Enhancements:**

- Add variant input property for form components. [\#15328](https://github.com/primefaces/primeng/issues/15328)
- Fileupload | add headerTemplate & emptyTemplate. [\#15430](https://github.com/primefaces/primeng/issues/15430)
- Multiselect | add loadingIconTemplate [\#15431](https://github.com/primefaces/primeng/issues/15431)

**Fixed bugs:**

- Split Button: Aria Label not correctly working [\#15342](https://github.com/primefaces/primeng/issues/15342)
- Scroller: When itemSize is not set, scrolling to top results in component crash [\#15395](https://github.com/primefaces/primeng/issues/15395)
- Tree: Search results are not updated when new data is added [\#15193](https://github.com/primefaces/primeng/issues/15193)
- MegaMenu | Keyboard navigation is broken [\#15110](https://github.com/primefaces/primeng/issues/15110)
- Component: Paginator aria replacement problem [\#15413](https://github.com/primefaces/primeng/issues/15413)
- primeNg timeline vertical alignment broken in case of small devices [\#14582](https://github.com/primefaces/primeng/issues/14582)
- Dropdown loses focus in accordion when using arrow keys [\#14953](https://github.com/primefaces/primeng/issues/14953)
- Calendar: minDate bug when using 12 hourFormat [\#15286](https://github.com/primefaces/primeng/issues/15286)
- p-timeline not mobile responsive in the template section of the timeline documentation [\#15424](https://github.com/primefaces/primeng/issues/15424)
- Fileupload and autocomplete: problems with input transform function [\#15332](https://github.com/primefaces/primeng/issues/15332)
- DynamicDialog: closeOnEscape and dismissableMask not working in combination with closable=false [\#15401](https://github.com/primefaces/primeng/issues/15401)
- TieredMenu Submenus do not display within viewport [\#13929](https://github.com/primefaces/primeng/issues/13929)
- keyboard event code is coming as empty for backspace [\#15442](https://github.com/primefaces/primeng/issues/15442)
- p-menu w/ popup: enter key on number pad doesn't select menu item (accessibility issue) [\#15415](https://github.com/primefaces/primeng/issues/15415)
- Broken Unit Tests [\#15416](https://github.com/primefaces/primeng/issues/15416)

## [17.15.0](https://github.com/primefaces/primeng/tree/17.15.0) (2024-04-26)

[Full Changelog](https://github.com/primefaces/primeng/compare/17.14.1...17.15.0)

**Deprecated:**

- MultiSelect | Deprecate checkicon template [\#15374](https://github.com/primefaces/primeng/issues/15374)

**Implemented New Features and Enhancements:**

- MultiSelect | Add new checkbox templates [\#15373](https://github.com/primefaces/primeng/issues/15373)
- Autocomplete: optionValue support [\#14599](https://github.com/primefaces/primeng/issues/14599)

**Fixed bugs:**

- Component: colorPicker - color not updated in selection square with reactive forms [\#15266](https://github.com/primefaces/primeng/issues/15266)
- Component: Checkbox; Array value not working when using with formControlName [\#15185](https://github.com/primefaces/primeng/issues/15185)
- Component: p-fileUpload mode=advanced auto=true not uploading on select [\#15212](https://github.com/primefaces/primeng/issues/15212)
- Dropdown: 'Enter' from numeric pad does not select option [\#15016](https://github.com/primefaces/primeng/issues/15016)
- Component: TreeSelect onFilter returned object [\#15379](https://github.com/primefaces/primeng/issues/15379)
- p-calendar "Date After" filters do not exclude date inclusive [\#14886](https://github.com/primefaces/primeng/issues/14886)
- Dialog: Dialog moves to another position instead of closing after pressing close button [\#15022](https://github.com/primefaces/primeng/issues/15022)
- FilterService: match modes "equals" and "not equals" do not work with numeric filter on fractional values [\#14978](https://github.com/primefaces/primeng/issues/14978)
- TreeSelect Disabled State Not Updating Properly [\#15378](https://github.com/primefaces/primeng/issues/15378)
- Treeselect: Scroll height should be removed when there are no result in treeselect-items. [\#15349](https://github.com/primefaces/primeng/issues/15349)
- Component: KeyFilter [\#14639](https://github.com/primefaces/primeng/issues/14639)
- Menubar: Enter key moves focus at first menuitem [\#15040](https://github.com/primefaces/primeng/issues/15040)
- Fileupload breaks http requests interceptor cycle when imported in a standalone context [\#15360](https://github.com/primefaces/primeng/issues/15360)
- Divider: dotted vertical divider is not working [\#15350](https://github.com/primefaces/primeng/issues/15350)
- SpeedDial: Non-linear menu items are misaligned [\#15367](https://github.com/primefaces/primeng/issues/15367)
- Table: Column resize not working on Ipads/Tablets [\#14803](https://github.com/primefaces/primeng/issues/14803)
- Table: breakpoint property has wrong default value [\#15306](https://github.com/primefaces/primeng/issues/15306)
- Component: Table #15302 [\#15303](https://github.com/primefaces/primeng/issues/15303)
- p-editor only shows unstyled buttons when it's inside of p-sidebar [\#15297](https://github.com/primefaces/primeng/issues/15297)
- Tooltip does not hide on multiSelect clear [\#15304](https://github.com/primefaces/primeng/issues/15304)
- Component: Card [\#15013](https://github.com/primefaces/primeng/issues/15013)

## [17.14.1](https://github.com/primefaces/primeng/tree/17.14.1) (2024-04-19)

[Full Changelog](https://github.com/primefaces/primeng/compare/17.14.0...17.14.1)

**Fixed bugs:**

- Stepper | Core css is overriden and broken [\#15317](https://github.com/primefaces/primeng/issues/15317)

## [17.14.0](https://github.com/primefaces/primeng/tree/17.14.0) (2024-04-19)

[Full Changelog](https://github.com/primefaces/primeng/compare/17.13.0...17.14.0)

**Deprecated:**

- Badge | Deprecate "size" property [\#15314](https://github.com/primefaces/primeng/issues/15314)

**Implemented New Features and Enhancements:**

- Avatar and Badge use the same size attribute, add badgeSize property for badge [\#12959](https://github.com/primefaces/primeng/issues/12959)

**Fixed bugs:**

- Badge directive with badgeDisabled condition not working [\#12736](https://github.com/primefaces/primeng/issues/12736)
- Toast: Close button is missing in Aura theme [\#15285](https://github.com/primefaces/primeng/issues/15285)
- Messages: OnClose event [\#15295](https://github.com/primefaces/primeng/issues/15295)
- MeterGroup | Add explanation of MeterItem for docs [\#15284](https://github.com/primefaces/primeng/issues/15284)
- TabMenu: In Aura theme, active tab underline does not update properly when using routes with asynchronous resolvers [\#15269](https://github.com/primefaces/primeng/issues/15269)
- Dropdown in Table Filter Menu Fails to Apply Filter When appendTo="body" Is Used [\#15233](https://github.com/primefaces/primeng/issues/15233)
- Pasting Valid data into a pKeyFilter field not possible [\#12316](https://github.com/primefaces/primeng/issues/12316)
- p-table passing any expandedRowKeys will cause table to not expand anymore [\#15270](https://github.com/primefaces/primeng/issues/15270)
- Autofocus [\#13082](https://github.com/primefaces/primeng/issues/13082)
- In a Dynamic Dialog that is opened from another Dynamic Dialog, we can not press Tab to focus on the next field [\#10472](https://github.com/primefaces/primeng/issues/10472)
- AutoFocus for Dropdown: Does not work inside dialogComponent. [\#14010](https://github.com/primefaces/primeng/issues/14010)
- Component: Dynamic Dialog's Autofocus on Close Button [\#13162](https://github.com/primefaces/primeng/issues/13162)
- Component: Messages [\#15260](https://github.com/primefaces/primeng/issues/15260)
- MultiSelect: Scroll functionality lost upon closing modal overlay [\#15254](https://github.com/primefaces/primeng/issues/15254)
- MultiSelect: Aria-checked attribute is not allowed [\#15246](https://github.com/primefaces/primeng/issues/15246)
- TreeSelect: ARIA hidden element must not be focusable or contain focusable elements [\#15244](https://github.com/primefaces/primeng/issues/15244)
- p-table: columnFilter of type numeric are no longer working [\#15264](https://github.com/primefaces/primeng/issues/15264)
- Autocomplete: Down/Up arrows trigger (onSelect) event when autoHighlight="true" [\#15208](https://github.com/primefaces/primeng/issues/15208)
- Component: pDropdown wrapper [\#15115](https://github.com/primefaces/primeng/issues/15115)

## [17.13.0](https://github.com/primefaces/primeng/tree/17.13.0) (2024-04-09)

[Full Changelog](https://github.com/primefaces/primeng/compare/17.12.0...17.13.0)
**Breaking Changes:**

- SplitButton | new input properties [\#14426](https://github.com/primefaces/primeng/issues/14426)

**Implemented New Features and Enhancements:**

- New Theme | Aura [\#15127](https://github.com/primefaces/primeng/issues/15127)
- Dropdown, MultiSelect | Accessibility Enhancements [\#15197](https://github.com/primefaces/primeng/issues/15197)
- SplitButton | add menuButtonDisabled and buttonDisabled inputs to manage disabled states of button and menu dropdown button [\#14600](https://github.com/primefaces/primeng/issues/14600)
- Incorrect type of InputNumberInputEvent.value [\#15206](https://github.com/primefaces/primeng/issues/15206)
- Showcase | Update to PrimeIcons 7.0.0 [\#15201](https://github.com/primefaces/primeng/issues/15201)
- p-calendar unable to select all times when time period is less than an hour [\#10358](https://github.com/primefaces/primeng/issues/10358)
- Paginator: The dropdownItemTemplate property can't be configured to target the "jump to page" dropdown instead of the "rows per page" dropdown [\#14269](https://github.com/primefaces/primeng/issues/14269)
- Calendar | enable minDate & maxDate to be nullable [\#15146](https://github.com/primefaces/primeng/issues/15146)
- Calendar | add option to start week numbers from first day of the year [\#12711](https://github.com/primefaces/primeng/issues/12711)
- Menu/TieredMenu: First Element focussed when opening by button trigger [\#13818](https://github.com/primefaces/primeng/issues/13818)
- DynamicDialog | Add child component reference on component load [\#15145](https://github.com/primefaces/primeng/issues/15145)
- Picklist: ul item lists are missing a label [\#14944](https://github.com/primefaces/primeng/issues/14944)
- Steps: Update link element attributes [\#15133](https://github.com/primefaces/primeng/issues/15133)
- Dialog: Missing Aria Label on Maximize button [\#14949](https://github.com/primefaces/primeng/issues/14949)
- Component: p-listbox missing aria-label [\#15084](https://github.com/primefaces/primeng/issues/15084)
- Component: TreeSelect with Virtual Scroll [\#13772](https://github.com/primefaces/primeng/issues/13772)

**Fixed bugs:**

- DynamicDialog: accessibility- CloseAriaLabel not working [\#15144](https://github.com/primefaces/primeng/issues/15144)
- Autocomplete: multiple and readonly still show button to remove options [\#15188](https://github.com/primefaces/primeng/issues/15188)
- Calendar: The ellipsis is not displayed when the placeholder is not fully visible [\#15168](https://github.com/primefaces/primeng/issues/15168)
- Component: Dropdown. After closing the overlay, the p-overflow-hidden class is not deleted if overlay mode is modal [\#15186](https://github.com/primefaces/primeng/issues/15186)
- MultiSelect: Pre-selected disabled options are deselected by filterting and clicking toggleAll (deselect) [\#15229](https://github.com/primefaces/primeng/issues/15229)
- Component: Table/Paginator - pageLinks/pageLinkSize do not affect number of page links after initialization [\#15231](https://github.com/primefaces/primeng/issues/15231)
- Flags icons for US is wrong [\#15231](https://github.com/primefaces/primeng/issues/15231)
- p-treeTableHeaderCheckbox doesn't select/unselect all when TreeTable has dataKey property [\#9188](https://github.com/primefaces/primeng/issues/9188)
- TreeTable | Partial selection doesn't work correctly on inital load. [\#15158](https://github.com/primefaces/primeng/issues/15158)
- InputOtp = > backspace key doesn't work @ Template [\#15200](https://github.com/primefaces/primeng/issues/15200)
- p-cascadeSelect options: not change after new data in array of options [\#14698](https://github.com/primefaces/primeng/issues/14698)
- InputOtp integerOnly= true => no response to the numeric keypad [\#15195](https://github.com/primefaces/primeng/issues/15195)
- p-fileUpload auto file upload not working in advanced mode [\#15150](https://github.com/primefaces/primeng/issues/15150)
- Component: MultiSelect use listitem semantically [\#15002](https://github.com/primefaces/primeng/issues/15002)
- Component: MultiSelect aria required children [\#15001](https://github.com/primefaces/primeng/issues/15001)
- Multiselect: aria attributes should not be set on li elements [\#14946](https://github.com/primefaces/primeng/issues/14946)
- Multi select dropdown multiSelectItem missing role='option'. [\#14958](https://github.com/primefaces/primeng/issues/14958)
- Component: p-dropdown [\#15112](https://github.com/primefaces/primeng/issues/15112)
- Component: Dropdown | dropdown box missing the required children for the given role. [\#15123](https://github.com/primefaces/primeng/issues/15123)
- Component: Dropdown | ARIA hidden element must not be focusable or contain focusable elements [\#15116](https://github.com/primefaces/primeng/issues/15116)
- Update broken styles of stepper [\#15173](https://github.com/primefaces/primeng/issues/15173)
- Input properties defined using the setter/getter are not properly documented [\#14770](https://github.com/primefaces/primeng/issues/14770)
- TreeTable | wrong value comparison [\#15178](https://github.com/primefaces/primeng/issues/15178)
- Component: Table & Scroller [\#14205](https://github.com/primefaces/primeng/issues/14205)
- p-dropdown: Missing ariaLabel when in editable = true [\#15122](https://github.com/primefaces/primeng/issues/15122)
- Calendar: Showing start Date instead of end Date when set two dates for the data binding property [\#13953](https://github.com/primefaces/primeng/issues/13953)
- Multiselect: Accesibility - no label for "toggle all" div and "filter" text box [\#14945](https://github.com/primefaces/primeng/issues/14945)
- Calendar | onTodayClick emits wrong value [\#15148](https://github.com/primefaces/primeng/issues/15148)
- Panelmenu: Issue with navigating by Tab through submenu items [\#13630](https://github.com/primefaces/primeng/issues/13630)
- Component: InputNumber with maxlength attribute [\#13704](https://github.com/primefaces/primeng/issues/13704)
- p-tag: style not change dynamically [\#12665](https://github.com/primefaces/primeng/issues/12665)
- Table: When removing the filter constraint it should not filter when showApplyButton is visible [\#15032](https://github.com/primefaces/primeng/issues/15032)
- FileUpload: Missing form label (a11y) [\#15137](https://github.com/primefaces/primeng/issues/15137)
- InputOpt: IntegerOnly does not work with numpad [\#15129](https://github.com/primefaces/primeng/issues/15129)
- p-calendar in range mode does not allow manually typing single date [\#14590](https://github.com/primefaces/primeng/issues/14590)
- p-calendar in range mode does not allow manually typing in same start and end date [\#12286](https://github.com/primefaces/primeng/issues/12286)

## [17.12.0](https://github.com/primefaces/primeng/tree/17.12.0) (2024-03-21)

[Full Changelog](https://github.com/primefaces/primeng/compare/17.11.0...17.12.0)

**Implemented New Features and Enhancements:**

- New Component | InputOtp [\#15101](https://github.com/primefaces/primeng/issues/15101)
- New Component | Stepper [\#15100](https://github.com/primefaces/primeng/issues/15100)
- Chips | Make clear method public [\#15109](https://github.com/primefaces/primeng/issues/15109)
- Dialog: Ensures every ARIA dialog and alertdialog node has an accessible name. [\#14950](https://github.com/primefaces/primeng/issues/14950)
- Steps: Invalid and unnecessary tablist role structure [\#15099](https://github.com/primefaces/primeng/issues/15099)
- p-chip: Missing button role on a remove icon [\#15095](https://github.com/primefaces/primeng/issues/15095)
- Message | Add onClose emitter [\#14982](https://github.com/primefaces/primeng/issues/14982)
- Table / Filter Row: Form elements missing aria-label [\#15024](https://github.com/primefaces/primeng/issues/15024)
- Calendar, TreeSelect, MultiSelect: Invalid aria-controls attribute value. Overlay missing an id attribute. [\#14980](https://github.com/primefaces/primeng/issues/14980)
- type of InputNumberInputEvent.value is "number | string", cause it can be string when there is nothing accept "-" (minus sign) [\#15076](https://github.com/primefaces/primeng/issues/15076)
- AutoComplete | clear input field if showClear="true" [\#15078](https://github.com/primefaces/primeng/issues/15078)

**Fixed bugs:**

- Table | Row Expansion and Selection not Working Together [\#14081](https://github.com/primefaces/primeng/issues/14081)
- TieredMenu: Keyboard navigation does not skip non-visible menu items [\#15058](https://github.com/primefaces/primeng/issues/15058)
- Calendar: the calendar disables the year if minDate is set to the current month [\#13919](https://github.com/primefaces/primeng/issues/13919)
- Picklist items deleted: On using Ctrl+A to select all, then right clicking on item it gets removed from the list [\#15046](https://github.com/primefaces/primeng/issues/15046)
- p-tree: Parent node always undefined in node selection events when Virtual Scrolling is enabled [\#12718](https://github.com/primefaces/primeng/issues/12718)
- Component: p-table column order not restored [\#14888](https://github.com/primefaces/primeng/issues/14888)
- p-table: Date filter not working [\#14987](https://github.com/primefaces/primeng/issues/14987)
- TreeSelect: 'itemcheckboxicon' issue [\#15086](https://github.com/primefaces/primeng/issues/15086)
- Component: p-dropdown (onBlur) is not fired when a value is not selected [\#15049](https://github.com/primefaces/primeng/issues/15049)
- whole page & browser tab is hanging after 17.11 update [\#15057](https://github.com/primefaces/primeng/issues/15057)
- MenuItem: Update of 'expanded' and 'label' properties not working [\#14893](https://github.com/primefaces/primeng/issues/14893)
- p-listbox empty filter message is not being shown [\#14459](https://github.com/primefaces/primeng/issues/14459)
- p-contextMenu: Neither (onHide) Nor (onShow) event is being triggered when you right click twice continuously on same or other records [\#14962](https://github.com/primefaces/primeng/issues/14962)
- Showcase | Update angular packages to 17.3x [\#15125](https://github.com/primefaces/primeng/issues/15125)

## [17.11.0](https://github.com/primefaces/primeng/tree/17.11.0) (2024-03-14)

[Full Changelog](https://github.com/primefaces/primeng/compare/17.10.0...17.11.0)

**Implemented New Features and Enhancements:**

- p-chip: Image does not have an alt attribute [\#15000](https://github.com/primefaces/primeng/issues/15000)
- Numpad Enter Key Ineffective for Option Selection [\#15027](https://github.com/primefaces/primeng/issues/15027)
- p-chip: aria-label is not applied to remove icon [\#14973](https://github.com/primefaces/primeng/issues/14973)

**Fixed bugs:**

- Calendar: The lowest year in the Year navigator dropdown remains disabled when we are applying minDate in date selector [\#14839](https://github.com/primefaces/primeng/issues/14839)
- Component: MultiSelect [\#14617](https://github.com/primefaces/primeng/issues/14617)
- Calendar: Error on time selection in with range mode [\#15005](https://github.com/primefaces/primeng/issues/15005)
- Table filter set undefined [\#14588](https://github.com/primefaces/primeng/issues/14588)
- p-table: stateful table filters are not properly reset [\#14903](https://github.com/primefaces/primeng/issues/14903)
- PrimeNG docs for p-table - Template example missing crucial property first [\#14983](https://github.com/primefaces/primeng/issues/14983)
- Component: p-table column order not restored [\#14888](https://github.com/primefaces/primeng/issues/14888)
- MenuItem: Update of 'expanded' and 'label' properties not working [\#14893](https://github.com/primefaces/primeng/issues/14893)
- p-inputnumber: multiple problems when input number looses focus [\#15014](https://github.com/primefaces/primeng/issues/15014)
- TreeSelect popup closes when unchecking nodes [\#13698](https://github.com/primefaces/primeng/issues/13698)
- Component: Menubar "Duplicate id aria" a11y [\#14972](https://github.com/primefaces/primeng/issues/14972)
- Dropdown: aria-expanded attribute added to input when setting dropdown editable to true [\#14969](https://github.com/primefaces/primeng/issues/14969)
- Docs: Only first parameter is shown [\#14942](https://github.com/primefaces/primeng/issues/14942)

## [17.10.0](https://github.com/primefaces/primeng/tree/17.10.0) (2024-03-07)

[Full Changelog](https://github.com/primefaces/primeng/compare/17.9.0...17.10.0)

**Implemented New Features and Enhancements:**

- ColorPicker: Form elements must have labels [\#14941](https://github.com/primefaces/primeng/issues/14941)

**Fixed bugs:**

- treetable, treeselect: wrong type information in jsdoc for node events [\#14939](https://github.com/primefaces/primeng/issues/14939)
- Icons: Wrong value for PrimeIcons.SORT_ALPHA_ALT_DOWN and others [\#14965](https://github.com/primefaces/primeng/issues/14965)
- Multiselect | TypeError: option.toLocaleLowerCase is not a function [\#14960](https://github.com/primefaces/primeng/issues/14960)
- Dropdown: TypeError: this.getOptionLabel(...).toLocaleLowerCase is not a function [\#14865](https://github.com/primefaces/primeng/issues/14865)
- Tree: If user filter tree nodes and then lazy load new children (with .key prop) - nodeClick event is not emitted [\#14723 (https://github.com/primefaces/primeng/issues/14723)
- Tree: Certain ARIA roles must be contained by particular parents [\#14913](https://github.com/primefaces/primeng/issues/14913)
- Tree: Node drop points are not contained in a ul or ol [\#14911](https://github.com/primefaces/primeng/issues/14911)
- Tree: ARIA attributes must conform to valid values [\#14912](https://github.com/primefaces/primeng/issues/14912)
- Scroll bar for the base page reappears after closing a secondary modal despite one modal still being open [\#14933](https://github.com/primefaces/primeng/issues/14933)
- Drag-and-Drop Functionality Disrupted by extra tag (div) in <td> Tag [\#14935](https://github.com/primefaces/primeng/issues/14935)
- Table, pFrozenColumn: Frozen columns are extremely slow and kick off many change detection cycles [\#14579](https://github.com/primefaces/primeng/issues/14579)
- Dropdown: Clicking on currently selected item no longer closes the list [\#14917](https://github.com/primefaces/primeng/issues/14917)

## [17.9.0](https://github.com/primefaces/primeng/tree/17.9.0) (2024-02-29)

[Full Changelog](https://github.com/primefaces/primeng/compare/17.8.0...17.9.0)

**Implemented New Features and Enhancements:**

- New Component | MeterGroup [\#14898](https://github.com/primefaces/primeng/issues/14898)
- New Component | ButtonGroup [\#14897](https://github.com/primefaces/primeng/issues/14897)
- New Component | FloatLabel [\#14899](https://github.com/primefaces/primeng/issues/14899)
- New Components | IconField & InputIcon [\#14896](https://github.com/primefaces/primeng/issues/14896)

**Fixed bugs:**

- Component: Autocomplete [\#14806](https://github.com/primefaces/primeng/issues/14806)
- p-inputNumber: LeftArrowKey not working for selected input [\#14869](https://github.com/primefaces/primeng/issues/14869)
- Reopen issue #11442 p-inputNumber cannot use the decimal separator of the digital keyboard when the separator is a comma [\#12626](https://github.com/primefaces/primeng/issues/12626)
- Calendar, TreeSelect, MultiSelect, AutoComplete, CascadeSelect, Table | aria-expanded attribute is undefined and aria-controls attribute referencing a hidden element [\#14358](https://github.com/primefaces/primeng/issues/14358)
- DropDown: aria-controls referencing an element that doesn't exist. [\#14851](https://github.com/primefaces/primeng/issues/14851)
- Dropdown: aria-expanded attribute not present. [\#14850](https://github.com/primefaces/primeng/issues/14850)
- Dropdown attr aria-expanded missing because undefined value [\#14832](https://github.com/primefaces/primeng/issues/14832)
- multiselect: filter not working [\#14835](https://github.com/primefaces/primeng/issues/14835)
- TabMenu: TabChange doesn't update Inkbar [\#14867](https://github.com/primefaces/primeng/issues/14867)
- InputNumberInputEvent value type appears to be incorrect [\#14831](https://github.com/primefaces/primeng/issues/14831)
- Theming: Wrong Icon in documentation [\#14872](https://github.com/primefaces/primeng/issues/14872)

## [17.8.0](https://github.com/primefaces/primeng/tree/17.8.0) (2024-02-23)

[Full Changelog](https://github.com/primefaces/primeng/compare/17.7.0...17.8.0)

**Implemented New Features and Enhancements:**

- Component: Chips. No ability to limit max length of chip [\#14592](https://github.com/primefaces/primeng/issues/14592)
- Sidebar : Combination of role 'complementary' and aria-modal attribute causes accessibility violation. [\#14818](https://github.com/primefaces/primeng/issues/14818)

**Fixed bugs:**

- DropDown: Making form touched on clearing pre filled values. [\#14836](https://github.com/primefaces/primeng/issues/14836)
- Component: MultiSelect (p-multiSelect) no longer emits an event when all items are selected or deselected [\#14252](https://github.com/primefaces/primeng/issues/14252)
- p-multiselect: onChange event is not triggered for multiselect's filter select all/unselect all [\#14252](https://github.com/primefaces/primeng/issues/14252)
- Component: Multiselect onChange not called [\#14807](https://github.com/primefaces/primeng/issues/14807)
- Tabview: Forward Button Visible with Fractions [\#14785](https://github.com/primefaces/primeng/issues/14785)
- ContextMenu: appentTo w/ template variable causes error when ContextMenu is destroyed [\#14793](https://github.com/primefaces/primeng/issues/14793)
- FileUpload Component [\#14789](https://github.com/primefaces/primeng/issues/14789)
- Component: Table "Ctrl + A" selects all rows even in selectionMode "single" [\#14795](https://github.com/primefaces/primeng/issues/14795)
- TabView: Scroll buttons are not displayed when adding tabPanel dynamically [\#13530](https://github.com/primefaces/primeng/issues/13530)
- DomHandler: getFocusableElements returns elements with hidden parents [\#14691](https://github.com/primefaces/primeng/issues/14691)
- Component: Dropdown - If editable = true and filter = true and you start typing, it will search by default but not start editing. [\#14567](https://github.com/primefaces/primeng/issues/14567)
- dropdown: selected, disabled option not rendered when using selectedItem template [\#14809](https://github.com/primefaces/primeng/issues/14809)
- Component: Dropdown Selected option not shown while typing in filter if it has value null, while having selectedItem template [\#14815](https://github.com/primefaces/primeng/issues/14815)
- Dropdown: Placeholder is not displayed when using a combination of reactive forms and selectedItem template [\#14801](https://github.com/primefaces/primeng/issues/14801)
- Dropdown: Dropdown no longer closes when clicking the currently selected option [\#14811](https://github.com/primefaces/primeng/issues/14811)
- Table: ColumnFilter not hiding when another filter icon clicked and previously any input field clicked in still in focus [\#14775](https://github.com/primefaces/primeng/issues/14775)
- Checkbox: Disabled checkboxes appear writable until they receive focus [\#14819](https://github.com/primefaces/primeng/issues/14819)
- Calendar: Autofocus not working [\#14745](https://github.com/primefaces/primeng/issues/14745)
- When p-chart is put into a p-fieldset, the chart is not responsive anymre [\#14739](https://github.com/primefaces/primeng/issues/14739)

## [17.7.0](https://github.com/primefaces/primeng/tree/17.7.0) (2024-02-14)

[Full Changelog](https://github.com/primefaces/primeng/compare/17.6.0...17.7.0)

**Implemented New Features and Enhancements:**

- Dropdown, MultiSelect, AutoComplete, CascadeSelect: aria-label missing from inner ul element [\#14790](https://github.com/primefaces/primeng/issues/14790)
- Autocomplete: emptyMessage is not showed, when no item fit condition [\#14744](https://github.com/primefaces/primeng/issues/14744)
- ProgressSpinner: Unable to set aria-label [\#14798](https://github.com/primefaces/primeng/issues/14798)

**Fixed bugs:**

- Dropdown: invalid text after cleaning via ngModel [\#14784](https://github.com/primefaces/primeng/issues/14784)
- Component: p-dropdown emits changes when selected option did not change [\#14788](https://github.com/primefaces/primeng/issues/14788)
- Password: Hand/Pointer icon not displayed while hovering over the eye icon in password ToggleMask mode [\#14724](https://github.com/primefaces/primeng/issues/14724)
- Component: p-dropdown filterValue initial value is ignored and binding not working [\#14586](https://github.com/primefaces/primeng/issues/14586)
- ContextMenu: Double opacity applied to disabled items [\#14773](https://github.com/primefaces/primeng/issues/14773)
- dropdown: selected, disabled option not rendered [\#14716](https://github.com/primefaces/primeng/issues/14716)
- TreeSelect: Incorrect alignment in TreeSelect on filter [\#14764](https://github.com/primefaces/primeng/issues/14764)
- Multiselect: headerCheckboxViewChild not found [\#14737](https://github.com/primefaces/primeng/issues/14737)
- MultiSelect: Incorrect Alignment in multiselect dropdown on filter [\#14755](https://github.com/primefaces/primeng/issues/14755)
- Multiselect with string array search not working [\#12854](https://github.com/primefaces/primeng/issues/12854)
- Chips and Timeline: Typo error 'seperator' instead 'separator' [\#14783](https://github.com/primefaces/primeng/issues/14783)
- Remove CodeSandbox from the examples. [\#14792](https://github.com/primefaces/primeng/issues/14792)
- p-chips: [addOnTab] feature has no effect. Tab key should make a chip and keep focus in the text box. [\#14706](https://github.com/primefaces/primeng/issues/14706)

## [17.6.0](https://github.com/primefaces/primeng/tree/17.6.0) (2024-02-07)

[Full Changelog](https://github.com/primefaces/primeng/compare/17.5.0...17.6.0)

**Implemented New Features and Enhancements:**

- Dropdown | make clear method public for better DX [\#14641](https://github.com/primefaces/primeng/issues/14641)

**Fixed bugs:**

- MultiSelect: selectedItemsLabel is not localized (re-opened) [\#14554](https://github.com/primefaces/primeng/issues/14554)
- Component: Calendar isn't show initial value from FormControl/ngModel [\#14616](https://github.com/primefaces/primeng/issues/14616)
- Component: Dropdown removing a letter from filter that comes after a whitespace ' ' removes the whitespace [\#14701](https://github.com/primefaces/primeng/issues/14701)
- Component: p-multiselect - double click on multiselect "button" causes modal window to jump around before disappearing [\#14442](https://github.com/primefaces/primeng/issues/14442)
- Virtual Scroll Jumping Backwards [\#14298](https://github.com/primefaces/primeng/issues/14298)
- p-dropdown: dropdown options float to the top when searching [\#14659](https://github.com/primefaces/primeng/issues/14659)
- Dropdown: Key events not correctly working when filter is enabled [\#14189](https://github.com/primefaces/primeng/issues/14189)
- Component: Dropdown| closing overlay on pressing enter key on filter input [\#14708](https://github.com/primefaces/primeng/issues/14708)
- Component: p-Dropdown placeholder/values not displayed [\#14695](https://github.com/primefaces/primeng/issues/14695)
- TreeSelect: When using reactive form disabled input doesn't affect [\#14662](https://github.com/primefaces/primeng/issues/14662)
- MultiSelect: dynamic text in placeholder is not displayed [\#14321](https://github.com/primefaces/primeng/issues/14321)
- Dropdown: dynamic text in placeholder is not displayed [\#14320](https://github.com/primefaces/primeng/issues/14320)
- Component: Dropdown TypeError: option.toLowerCase is not a function [\#14682](https://github.com/primefaces/primeng/issues/14682)
- Dropdown: "0" Value in optionValue, causes Label to be replaced by Placeholder [\#14715](https://github.com/primefaces/primeng/issues/14715)
- The scrollToIndex method on VirtualScroller does not scroll to the correct index when triggered twice. [\#14731](https://github.com/primefaces/primeng/issues/14731)
- Checkbox: Disabled property does not work when it's used with formControlName [\#14693](https://github.com/primefaces/primeng/issues/14693)
- PrimeNg p-columnFilter does not close on outside element click or scroll or search submit [\#14658](https://github.com/primefaces/primeng/issues/14658)
- Showcase | Remove stateful config [\#14752](https://github.com/primefaces/primeng/issues/14752)

## [17.5.0](https://github.com/primefaces/primeng/tree/17.5.0) (2024-02-01)

[Full Changelog](https://github.com/primefaces/primeng/compare/17.4.0...17.5.0)

**Implemented New Features and Enhancements:**

- AutoComplete | Description in the accessibility section for tab not working [\#14641](https://github.com/primefaces/primeng/issues/14641)

**Fixed bugs:**

- Component: InputNumber does not validate max on blur [\#14630](https://github.com/primefaces/primeng/issues/14630)
- p-dropdown: Filtering all items incorrectly clears the dropdown's selected value [\#14596](https://github.com/primefaces/primeng/issues/14596)
- Component: Dropdown [\#14367](https://github.com/primefaces/primeng/issues/14367)
- paginator missing p-paginator-top/bottom class [\#14679](https://github.com/primefaces/primeng/issues/14679)
- Component: Placeholder not working in dropdown Reactive Forms and Template [\#14679](https://github.com/primefaces/primeng/issues/14679)
- TabView with scrollable throws an exception [\#13332](https://github.com/primefaces/primeng/issues/13332)
- Component: TreeTable, dragging over table cells [\#14512](https://github.com/primefaces/primeng/issues/14512)
- p-calendar: validation is triggered before calendar is even touched [\#14542](https://github.com/primefaces/primeng/issues/14542)
- Referencing closed thread -> Responsive Stack and add [scrollable]="true" not working responsive stack #11331 [\#14667](https://github.com/primefaces/primeng/issues/14667)
- Table: built-in Ctrl+A errors when "rows" parameter is defined [\#14634](https://github.com/primefaces/primeng/issues/14634)
- p-autocomplete: maxlength doesn't work anymore [\#14595](https://github.com/primefaces/primeng/issues/14595)
- Dropdown: autoOptionFocus property not working [\#14655](https://github.com/primefaces/primeng/issues/14655)
- Dropdown: Unable to type in editable Dropdowns when filtering options onChange and current value is an option [\#14556](https://github.com/primefaces/primeng/issues/14556)
- p-MultiSelect: Clear Button does not work [\#14585](https://github.com/primefaces/primeng/issues/14585)
- Calendar: Calendar CSS breaks other Components [\#14606](https://github.com/primefaces/primeng/issues/14606)

## [17.4.0](https://github.com/primefaces/primeng/tree/17.4.0) (2024-01-24)

[Full Changelog](https://github.com/primefaces/primeng/compare/17.3.3...17.4.0)

**Implemented New Features and Enhancements:**

- MultiSelect: selectedItemsLabel is not localized [\#14554](https://github.com/primefaces/primeng/issues/14554)

**Fixed bugs:**

- p-columnFilter: Missing icons to the table column filter dialog [\#14613](https://github.com/primefaces/primeng/issues/14613)
- p-multiselect: Displaying the multiselect options dialog causes page to horizontally scroll [\#14611](https://github.com/primefaces/primeng/issues/14611)
- p-calendar: Doesn't close on date selection in range mode [\#14558](https://github.com/primefaces/primeng/issues/14558)
- ConfirmPopup arror right side rendering defect [\#14557](https://github.com/primefaces/primeng/issues/14557)
- Dropdown: can't select input with Shift + Home / Shift + End [\#14540](https://github.com/primefaces/primeng/issues/14540)
- TreeTable: StyleClass wont apply [\#14559](https://github.com/primefaces/primeng/issues/14559)
- p-dropdown: optionValue is not working when object has property 'group' [\#14516](https://github.com/primefaces/primeng/issues/14516)
- Table pSelectableRow: cannot type space into an pInputText component [\#14531](https://github.com/primefaces/primeng/issues/14531)
- p-dropdown: Cannot clear dropdown programmatically [\#14544](https://github.com/primefaces/primeng/issues/14544)


## [17.3.3](https://github.com/primefaces/primeng/tree/17.3.3) (2024-01-18)

[Full Changelog](https://github.com/primefaces/primeng/compare/17.3.2...17.3.3)

**Fixed bugs:**

- Component: Carousel swipe not working properly on iOS devices [\#12942](https://github.com/primefaces/primeng/issues/12942)
- Autocomplete: focus not being applied when clicking around input [\#14530](https://github.com/primefaces/primeng/issues/14530)
- Chips: NumpadEnter being ignored [\#14578](https://github.com/primefaces/primeng/issues/14578)
- Component: Chips: Invalid aria attribute: aria-pointset (should be aria-posinset) [\#14568](https://github.com/primefaces/primeng/issues/14568)
- Button | StyleClass does not work as expected [\#14583](https://github.com/primefaces/primeng/issues/14583)
- Calendar: Calendar Icon has a default cursor on hover [\#14501](https://github.com/primefaces/primeng/issues/14501)
- SSR Duplicate elements with provideClientHydration() [\#14569](https://github.com/primefaces/primeng/issues/14569)
- TreeTable with scrollHeight="flex" shrinks the header as the table rows are expanded. [\#14523](https://github.com/primefaces/primeng/issues/14523)
- Table | Column filter in stateful is become 'undefined' [\#14571](https://github.com/primefaces/primeng/issues/14571)
- Component: dropdown - Editable dropdown does not change value to empty string [\#14546](https://github.com/primefaces/primeng/issues/14546)
- PrimeNG table filtering and sorting on each column- filter is not opening with keyboard [\#14545](https://github.com/primefaces/primeng/issues/14545)
- GalleriaThumbnail afterViewInit use platformBrowser instead of isPlatformBrowser [\#14553](https://github.com/primefaces/primeng/issues/14553)
- p-columnfilter: missing aria-label [\#14537](https://github.com/primefaces/primeng/issues/14537)
- Component: Chips. Duplicate validation is case sensitive [\#14550](https://github.com/primefaces/primeng/issues/14550)
- Paginator / Table: Configurable Dropdown Icon [\#9605](https://github.com/primefaces/primeng/issues/9605)
- Chart component should runOutsideOfAngular [\#14561](https://github.com/primefaces/primeng/issues/14561)
- Component: Table. Export CSV with cyrillic or chinese characters has broken encoding in Microsoft Excel [\#14562](https://github.com/primefaces/primeng/issues/14562)
- p-table: columnFilter p-calendar cropped by overflow [\#14564](https://github.com/primefaces/primeng/issues/14564)
- EditableColumn: error in ngOnChanges when input other than data changes [\#14525](https://github.com/primefaces/primeng/issues/14525)
- SplitButton contains a typo on "aria-haspopup" attribute [\#14533](https://github.com/primefaces/primeng/issues/14533)
- Calendar: Datepicker is hidden on PrimeNg homepage [\#14547](https://github.com/primefaces/primeng/issues/14547)

## ![LTS](https://www.primefaces.org/wp-content/uploads/2020/01/lts-icon-24.png "PrimeNG LTS") [17.18.18-lts](https://www.npmjs.com/package/primeng/v/17.18.18-lts) (2024-01-16)

**Fixed bugs:**
- v17-LTS: Wrong lts build [\#17410](https://github.com/primefaces/primeng/issues/17410)

## ![LTS](https://www.primefaces.org/wp-content/uploads/2020/01/lts-icon-24.png "PrimeNG LTS") [17.18.17-lts](https://www.npmjs.com/package/primeng/v/17.18.18-lts) (2024-01-16)

**Fixed bugs:**
- Components not exposed in npm package [17.18.16-lts] [\#17336](https://github.com/primefaces/primeng/issues/17336)
- v17-LTS: build folder is broken [\#17409](https://github.com/primefaces/primeng/issues/17409)


## [17.3.2](https://github.com/primefaces/primeng/tree/17.3.2) (2024-01-10)

[Full Changelog](https://github.com/primefaces/primeng/compare/17.3.1...17.3.2)

**Fixed bugs:**

- Panel: id increments within component [\#14508](https://github.com/primefaces/primeng/issues/14508)
- p-inputNumber: With suffix and minDigits > 0, negative numbers lead to an unexpected cursor jump and frozen inputs [\#13651](https://github.com/primefaces/primeng/issues/13651)
- AutoComplete: Unique option doesn't work [\#14505](https://github.com/primefaces/primeng/issues/14505)
- p-dropdown: selecting an option or clearing the value should clear the filter input [\#14503](https://github.com/primefaces/primeng/issues/14503)
- p-autocomplete: optionLabel input has wrong type [\#14468](https://github.com/primefaces/primeng/issues/14468)
- p-dropdown: Cannot clear dropdown value [\#14513](https://github.com/primefaces/primeng/issues/14513)
- p-checkbox firing onClick event twice when clicking the label if inputId is populated [\#14487](https://github.com/primefaces/primeng/issues/14487)
- p-multiselect is not resetting when using with reactive form [\#14490](https://github.com/primefaces/primeng/issues/14490)
- Dropdown: Infinite loop dynamic options array [\#14319](https://github.com/primefaces/primeng/issues/14319)
- Component: Dropdown TypeError: option.toLowerCase is not a function (PringNG 17.0 + 17.1) [\#14370](https://github.com/primefaces/primeng/issues/14370)
- Accordian : TextArea shortcuts are not working when used in Accordian Panels [\#14368](https://github.com/primefaces/primeng/issues/14368)
- Dropdown: required attribute not set in hidden input element [\#14322](https://github.com/primefaces/primeng/issues/14322)
- Component: p-treeSelect - Material Design theme does not highlight items [\#14453](https://github.com/primefaces/primeng/issues/14453)
- Calendar: component emit different format on load then after change [\#14484](https://github.com/primefaces/primeng/issues/14484)
- p-dropdown: FilterBy multiple values is not working [\#14492](https://github.com/primefaces/primeng/issues/14492)
- Table Virtual Scroll with Fixed Columns and Lazy Loading Causes Erratic Scrolling and Incomplete Data Display [\#14488](https://github.com/primefaces/primeng/issues/14488)

## [17.3.1](https://github.com/primefaces/primeng/tree/17.3.1) (2024-01-04)

[Full Changelog](https://github.com/primefaces/primeng/compare/17.3.0...17.3.1)

**Fixed bugs:**

- Table: Multiple selection with SHIFT/click does not work together with paginator and lazy loading [\#14140](https://github.com/primefaces/primeng/issues/14140)
- Toast | Close callback is not exposed in headless. [\#14483](https://github.com/primefaces/primeng/issues/14483)
- Exporting p-table with non exportable columns may lead in unecessary ending csvSeparator [\#14248](https://github.com/primefaces/primeng/issues/14248)
- Error loading dropdown menu after performing a filter on the field programmatically[\#14432](https://github.com/primefaces/primeng/issues/14432)
- Component: Tree checkbox disabled css not working [\#14251](https://github.com/primefaces/primeng/issues/14251)
- Dropdown | Component selects first option on tab press [\#14473](https://github.com/primefaces/primeng/issues/14473)
- Component: Sidebar. Cannot close sidebar programmatically [\#14450](https://github.com/primefaces/primeng/issues/14450)
- MegaMenu | Error: Cannot read properties of undefined [\#14476](https://github.com/primefaces/primeng/issues/14476)

## [17.3.0](https://github.com/primefaces/primeng/tree/17.3.0) (2023-12-28)

[Full Changelog](https://github.com/primefaces/primeng/compare/17.2.0...17.3.0)

**Breaking Changes:**

- Dropdown | Deprecate autoDisplayFirst property [\#14426](https://github.com/primefaces/primeng/issues/14426)

**Implemented New Features and Enhancements:**

- DynamicDialog: Need to turn off autofocus on first focusable element [\#13486](https://github.com/primefaces/primeng/issues/13486)
- Inconsistent filtering behavior in p-dropdown when options contain diacritics [\#10482](https://github.com/primefaces/primeng/issues/10482)

**Fixed bugs:**

- Component: ToggleButton [\#14443](https://github.com/primefaces/primeng/issues/14443)
- Tree removed css classes [\#14445](https://github.com/primefaces/primeng/issues/14445)
- Component: Sidebar [\#14254](https://github.com/primefaces/primeng/issues/14254)
- Overlay Panel: Interaction with components inside panel template cause panel to hide [\#14323](https://github.com/primefaces/primeng/issues/14323)
- Menu | itemClick requires double click in popup mode if items generated by function [\#13934](https://github.com/primefaces/primeng/issues/13934)
- Component: p-picklist [\#14420](https://github.com/primefaces/primeng/issues/14420)
- Component: Dropdown - If editable is true and optionValue is present, the selected option will not be shown [\#14427](https://github.com/primefaces/primeng/issues/14427)
- columnFilter: unwanted close on mouseup [\#14410](https://github.com/primefaces/primeng/issues/14410)
- p-paginator: not accessible [\#12684](https://github.com/primefaces/primeng/issues/12684)
- Tooltip arrow is broken [\#12579](https://github.com/primefaces/primeng/issues/12579)
- AutoComplete: (Multiple) Placeholder does not disappear after selecting item [\#14376](https://github.com/primefaces/primeng/issues/14376)
- Component: MenuItem's property visible wasn't working [\#14316](https://github.com/primefaces/primeng/issues/14316)
- TreeSelect: Trigger Button missing aria-label [\#14355](https://github.com/primefaces/primeng/issues/14355)
- p-menubar: ERROR TypeError: Cannot read properties of undefined (reading 'item') when clicking on disabled menu item [\#14434](https://github.com/primefaces/primeng/issues/14434)
- Table/Scroller: Scroller scrolls left when sorting columns [\#14421](https://github.com/primefaces/primeng/issues/14421)
- Multiselect: pTemplate="selectedItems" layout is empty on first render using Reactive forms [\#14424](https://github.com/primefaces/primeng/issues/14424)
- Menubar | submenuicon template does not work [\#14430](https://github.com/primefaces/primeng/issues/14430)

## [17.2.0](https://github.com/primefaces/primeng/tree/17.2.0) (2023-12-20)

[Full Changelog](https://github.com/primefaces/primeng/compare/17.1.0...17.2.0)

**Implemented New Features and Enhancements:**

- InputGroup | Add styleClass and style input properties [\#14404](https://github.com/primefaces/primeng/issues/14404)
- ContextMenu | Touch Device support [\#14375](https://github.com/primefaces/primeng/issues/14375)

**Fixed bugs:**

- Lara Light Teal: $highlightBg implementation defect [\#14414](https://github.com/primefaces/primeng/issues/14414)
- Table: Not able to provide custom Icons for column filter clear icon [\#14397](https://github.com/primefaces/primeng/issues/14397)
- BlockUI: entire page is blocked if "blocked" input contains true by default (even if a target is defined) [\#14230](https://github.com/primefaces/primeng/issues/14230)
- Inputnumber: Inputnumber#currency mode not allowing to remove minus sign for Dollar and INR fields. [\#14327](https://github.com/primefaces/primeng/issues/14327)
- Galleria: After images change not correct numVisible value in component. [\#14401](https://github.com/primefaces/primeng/issues/14401)
- Multiselect does not focus filter input [\#14387](https://github.com/primefaces/primeng/issues/14387)
- Accordion: TextArea shortcuts are not working when used in Accordian Panels [\#14368](https://github.com/primefaces/primeng/issues/14368)
- Component: Autocomplete with long list of options adds scrollbar to the whole page [\#14281](https://github.com/primefaces/primeng/issues/14281)
- Dropdown Empty Filter Message not displayed [\#14409](https://github.com/primefaces/primeng/issues/14409)
- PickList: Filtering bug, when moving item to target list [\#14334](https://github.com/primefaces/primeng/issues/14334)
- Drodown: Unable to type spaces in editable dropdowns [\#14377](https://github.com/primefaces/primeng/issues/14377)
- Table | Apply Rule and Remove Rule texts are not visible in column filter [\#14365](https://github.com/primefaces/primeng/issues/14365)
- Autocomplete: ForceSelection does not force selection - formControl value is changed even without selection [\#14389](https://github.com/primefaces/primeng/issues/14389)
- Table: Sort icons are not showing correct amount directions [\#14403](https://github.com/primefaces/primeng/issues/14403)
- Component: PanelMenu repeated rendering [\#14373](https://github.com/primefaces/primeng/issues/14373)
- Table | Resized column style is not applied (w/column reorder) [\#14386](https://github.com/primefaces/primeng/issues/14386)

## [17.1.0](https://github.com/primefaces/primeng/tree/17.1.0) (2023-12-13)

[Full Changelog](https://github.com/primefaces/primeng/compare/17.0.0...17.1.0)

**Implemented New Features and Enhancements:**

- DialogService | Add method to get instance [\#14352](https://github.com/primefaces/primeng/issues/14352)
- ConfirmPopup | Add headless template [\#14351](https://github.com/primefaces/primeng/issues/14351)
- ConfirmPopup | Add content template [\#14350](https://github.com/primefaces/primeng/issues/14350)
- Dialog | Add maskStyle input [\#14349](https://github.com/primefaces/primeng/issues/14349)
- Dialog | Add headless template [\#14348](https://github.com/primefaces/primeng/issues/14348)
- Toast | Add headless template [\#14347](https://github.com/primefaces/primeng/issues/14347)
- Sidebar | Add headless template [\#14346](https://github.com/primefaces/primeng/issues/14346)
- Progressbar | Add content template [\#14345](https://github.com/primefaces/primeng/issues/14345)
- DynamicDialog | Add breakpoints option to config [\#14344](https://github.com/primefaces/primeng/issues/14344)
- DynamicDialog | Template Support [\#14354](https://github.com/primefaces/primeng/issues/14354)
- ToggleButton | Add missing icon template [\#14286](https://github.com/primefaces/primeng/issues/14286)
- OverlayPanel | add missing aria attributes [\#14361](https://github.com/primefaces/primeng/issues/14361)

**Fixed bugs:**

- PickList | clicking on p-picklist would cause TypeError: Cannot read properties of undefined (reading 'getAttribute') [\#14339](https://github.com/primefaces/primeng/issues/14339)
- 16.3.1 regression: p-overlayPanel dismisses when making changes to nested p-multiSelect with appendTo="body" [\#14120](https://github.com/primefaces/primeng/issues/14120)
- multiselect: clicking directly on the svg icon closes the overlay [\#14335](https://github.com/primefaces/primeng/issues/14335)
- Update of MenuItem's 'expanded' property not working [\#14329](https://github.com/primefaces/primeng/issues/14329)
- Table: Apply and Clear text buttons for filter menu are missing [\#14289](https://github.com/primefaces/primeng/issues/14289)
- Menu | items don't receive p-focus class [\#14295](https://github.com/primefaces/primeng/issues/14295)
- Dropdown: Preselected value not shown when using reactive forms [\#14241](https://github.com/primefaces/primeng/issues/14241)
- ListBox: emptyMessage not working [\#14294](https://github.com/primefaces/primeng/issues/14294)
- AutoComplete | Float label goes down after losing focus w/ multiple [\#14297](https://github.com/primefaces/primeng/issues/14297)
- MultiSelect: selectionLimit & floating label regression [\#14299](https://github.com/primefaces/primeng/issues/14299)
- applyFocus() method is working only when dropdown is editable. [\#14051](https://github.com/primefaces/primeng/issues/14051)
- Removing an item from autocomplete closes p-OverlayPanel [\#14300](https://github.com/primefaces/primeng/issues/14300)
- Avatar | Missing alt attribute on image [\#14296](https://github.com/primefaces/primeng/issues/14296)

## [17.0.0](https://github.com/primefaces/primeng/tree/17.0.0) (2023-12-06)

[Full Changelog](https://github.com/primefaces/primeng/compare/17.0.0-rc.1...17.0.0)

**Implemented New Features and Enhancements:**

- Checkbox: Add blur event [\#13800](https://github.com/primefaces/primeng/issues/13800)

**Fixed bugs:**

- Calendar | Today doesn't receive focus [\#14256](https://github.com/primefaces/primeng/issues/14256)
- pMultiSelect: The filter isn't working as it did before, specifically in terms of filtering by label [\#14194](https://github.com/primefaces/primeng/issues/14194)
- EditorModule doesn't support SSR [\#8817](https://github.com/primefaces/primeng/issues/8817)
- Component: Button styleClass [\#13963](https://github.com/primefaces/primeng/issues/13963)
- TreeTable: treeTableToggler missing aria-label [\#14271](https://github.com/primefaces/primeng/issues/14271)
- p-dropdown: when filtering, placeholder is displayed even if there is a selected option [\#14282](https://github.com/primefaces/primeng/issues/14282)
- Table: p-columnFilter missing aria-label [\#14272](https://github.com/primefaces/primeng/issues/14272)
- Component: Multiselect Component Close Button Accessibility Issues - Close Button is empty + Screen Reader reads 'Unlabeled button' [\#13859](https://github.com/primefaces/primeng/issues/13859)
- p-dropdown: REGRESSION a value of null or '' was previously treated as valid dropdown values, now it looks like they are treated as undefined [\#14223](https://github.com/primefaces/primeng/issues/14223)
- AutoComplete: Change detection issue in dialog component [\#14262](https://github.com/primefaces/primeng/issues/14262)
- PrimeNG table is not honoring the sort column and sort order specified when groupRowsBy is added. [\#13773](https://github.com/primefaces/primeng/issues/13773)
- Menu: Accessibility rule F85. Lost focus on TAB [\#14246](https://github.com/primefaces/primeng/issues/14246)

## [17.0.0-rc.1](https://github.com/primefaces/primeng/tree/17.0.0-rc.1) (2023-11-29)

[Full Changelog](https://github.com/primefaces/primeng/compare/17.0.0-beta.1...17.0.0-rc.1)

**Breaking Changes:**

- Set all metaKeySelection to true by default [\#14244](https://github.com/primefaces/primeng/issues/14244)
- StyleClass | deprecate enterClass and leaveClass [\#14243](https://github.com/primefaces/primeng/issues/14243)
- InputSwitch | Rename InputSwitchOnChangeEvent [\#14228](https://github.com/primefaces/primeng/issues/14228)
- AutoComplete | Rename AutoCompleteOnSelectEvent [\#14229](https://github.com/primefaces/primeng/issues/14229)
- DataView | Remove primeflex dependency from component [\#14214](https://github.com/primefaces/primeng/issues/14214)

**Implemented New Features and Enhancements:**

- New Component | InputGroup [\#14133](https://github.com/primefaces/primeng/issues/14133)

**Fixed bugs:**

- Panel Menu: On Click Events of Panel-Submenu-List causes focus event on Panel Root List [\#14236](https://github.com/primefaces/primeng/issues/14236)
- Edit mode not closed on TAB in last cell of p-table [\#14221](https://github.com/primefaces/primeng/issues/14221)
- pMultiSelect: The maxSelectedLabels is set by default to 3 and is not undefinable, which is undesired for implementing the overflow ellipsis [\#14195](https://github.com/primefaces/primeng/issues/14195)
- Component: MultiSelect [\#14199](https://github.com/primefaces/primeng/issues/14199)

## [17.0.0-beta.1](https://github.com/primefaces/primeng/tree/17.0.0-beta.1) (2023-11-24)

[Full Changelog](https://github.com/primefaces/primeng/compare/16.9.1...17.0.0-beta.1)

**Implemented New Features and Enhancements:**

- TypeError: this.focusedItemInfo.mutate is not a function [\#14119](https://github.com/primefaces/primeng/issues/14119)
- Upgrade to Angular 17? [\#14063](https://github.com/primefaces/primeng/issues/14063)
