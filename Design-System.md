# Design System

This page outlines the Design System to support the Vue 3 Scaffold.

## Table of Contents

- [Design System Reference](#design-system-reference)
- [Headings](#headings)
- [Colours](#colours)
- [Button](#button)
- [Datatable](#datatable)
- [Toggle](#toggle)
- [Action button](#action-button)
- [Side panel](#side-panel)
- [Modal](#modal)
- [Toast](#toast)


## Design System Reference

A hierarchy of design systems currently exists to support new applications built using the Vue 3 Scaffold. These should be considered the default overarching design systems for British Columbia development projects using this scaffold. All decisions should also align with [Web Content Accessibility Guidelines (WCAG) 2.0 AA Conformance](https://www.w3.org/WAI/WCAG2AA-Conformance).

The [British Columbia DevHub Design System](https://developer.gov.bc.ca/Design-System/About-the-Design-System) supports development with components and style reference material, but is not specific to Vue.

[British Columbia Government web standards and guides](https://www2.gov.bc.ca/gov/content?id=1AA28225F41347FE9F8D0B4F1733CEFE), including the [Web style guide](https://www2.gov.bc.ca/gov/content?id=14FD003042FC422182796E84A6C343C9) and [Writing for the web](https://www2.gov.bc.ca/gov/content?id=3EF2EC6208D24914B98A3D3D099C93A1) support development with standards and guides.

This scaffold uses [PrimeVue](https://primevue.org) for default Vue 3 components, which have further [component documentation](https://primevue.org/autocomplete/).

## Headings

Headings

![HTML Tag: div, CSS Class: alert alert-primary](images/01_headings.png)

Use [heading levels](https://www.w3.org/WAI/tutorials/page-structure/headings/) as described by the World Wide Web Consortum to ensure WCAG 2.0 conformance. H1 headings are appropriate for main level page topics. Lower headings of each level should always be contained under higher heading levels. H3 can only appear under H2, H2 can only appear under H1, and so on.

Headings must be descriptive but brief. H1s should uniquely describe primary topics.

See [Writing for the Web: Writing headings and page titles](https://www2.gov.bc.ca/gov/content?id=8E987979EA6842D7BDE3EDEEA9331787) for more guidance on headings.

## Colours

Colours are based on the [British Columbia DevHub Design System Colour Palette](https://developer.gov.bc.ca/Design-System/Colour-Palette) and [Design Guidelines for the B.C. Visual Identity Program](https://www2.gov.bc.ca/gov/content?id=CCB4862101CD43C195FF395CAED00F95). This scaffold may include additional colours that support the core colours, any other colours chosen when using the scaffold should do this as wlel.

## Button

![HTML Tag: div, CSS Class: alert alert-primary](images/02_buttons.png)

Button components are provided in three default styles, with or without icons. Icons may be used if the imagery clearly describes the action, but should only be used if there is a clear relation between the icon chosen and resulting action. Primary style is intended for default journey patterns or main action choices, typically only used once per page or area within a page, such as a grouping of buttons. Secondary style is intended for supporting action choices. A button can also be disabled to prevent its use and is greyed out. A danger button is intended for actions with impactful consequences, such as deletion. A danger button can be styled in full colour like a primary button for the most dire consequences, such as permanent deletion.

* [British Columbia DevHub Design System](https://developer.gov.bc.ca/Design-System/About-the-Design-System) offers further guidance on buttons:
* [Primary Button](https://developer.gov.bc.ca/Design-System/Primary-Button)
* [Secondary Button](https://developer.gov.bc.ca/Design-System/Secondary-Button)
* [Disabled Button](https://developer.gov.bc.ca/Design-System/Disabled-Button)

## Datatable

![HTML Tag: div, CSS Class: alert alert-primary](images/03_datatable.png)
![HTML Tag: div, CSS Class: alert alert-primary](images/03b_datatable_selected.png)

Datatables are used to display data in a tabular format. Use column sorting in cases where alphanumeric sorting is advantageous for the user, such as in standard columns displaying text or numbers. [Toggles](#toggle) and [action buttons](#action-button) may be used.

See [PrimeVue DataTable](https://primevue.org/datatable/).

## Toggle

![HTML Tag: div, CSS Class: alert alert-primary](images/04_toggle.png)

Use toggles where two options exist for a user to select, usually when an "on" state enables a feature and an "off" state disables a feature.

## Action button

![HTML Tag: div, CSS Class: alert alert-primary](images/05_action.png)

Action buttons use [Font Awesome](https://fontawesome.com/) free icons to portray action concepts. Use hover/tooltips to portray the meaning of action buttons in as few words as possible. To be consistent, use only one implied meaning per icon throughout a website/application, such as a trash can icon always meaning delete.

## Side panel

![HTML Tag: div, CSS Class: alert alert-primary](images/07_sidepanel.png)

A side panel may be used to portray additional information, such as extra details related to a row in a [datatable](#datatable).

## Modal

![HTML Tag: div, CSS Class: alert alert-primary](images/08_modal_confirm.png)

Confirm modals allow a user to confirm an action or cancel it. The "X" icon also closes the modal, acting as a cancel.

![HTML Tag: div, CSS Class: alert alert-primary](images/09_modal_alert.png)

Alert modals make a user aware of an important piece of information that is of more importance than a [toast](#toast) might indicate, requiring the user observe and acknowledge the information in a modal.

![HTML Tag: div, CSS Class: alert alert-primary](images/10_modal_input.png)

An input modal is an example of a form within a modal, requiring user input. Use descriptions below input fields to explain the purpose or syntax of the input field. Asterisks denote required fields.

## Toast

![HTML Tag: div, CSS Class: alert alert-primary](images/11_toast_success.png)
![HTML Tag: div, CSS Class: alert alert-primary](images/12_toast_error.png)
![HTML Tag: div, CSS Class: alert alert-primary](images/13_toast_information.png)
![HTML Tag: div, CSS Class: alert alert-primary](images/14_toast_warning.png)

Toasts use [B.C. Government alert styling (DevHub)](https://developer.gov.bc.ca/Design-System/Alert-Banners) to portray information in a brief status message.

- Use success toasts to notify someone that a task is fully completed or a disruption is resolved.
- Use error toasts if a user has been prevented from achieving their goal or a task has not been completed.
- Use information toasts if more information is relevant to the user but is not related to the success status of the toast.
- Use warning toasts if an exception has occurred or an action has only been partially completed.



