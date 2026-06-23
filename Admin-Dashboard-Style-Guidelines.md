This guide documents the UI, content, and formatting conventions for Techtonica’s Admin dashboard page, found in [`/admin/dashboard`](https://testing.techtonica.org/admin/dashboard).

Use this guide when building or updating the Admin Dashboard, or when adding new dashboards on the Techtonica website.

Refer to the canva [Techtonica UI doc](https://www.canva.com/design/DAGdmRt2cdE/T7nD1x0sJ0mh3EP4ZyvUjA/edit) for site-wide styling guidelines. 
The relevant page for this feature is on page 09 Admin Dashboard - UI Elements. <br>
For the the newer canva [Techtonica](https://www.canva.com/design/DAGdcdkN9Do/kNVR3c_-YJo5xgnwXO1ZOg/edit) go to page 10 Admin Dashboard - UI Elements

## UI Elements

### Admin Box Cards

Cards in the Admin Dashboard are known as Admin Box with `class="admin-box"` and contain the below style
found in [‎static/sass/style.scss](https://github.com/Techtonica/techtonica.org/pull/729/changes#diff-3d47a0c9f91317f722c747f482164232eb864adcbdd0070bd99bae763f560ac4)
```css
.admin-box {
  flex-grow: 2;
  background-color: white;
  border-radius: 8px;
  box-shadow: 0 3px 5px 1px #ccc;
  margin: 1em;
  padding: 0.5em 1em;
}
```

There are two kinds of Admin Boxes so far:
- **Status Admin Boxes**: 
  - h4 header
  - SVG icon on the top right corner
  - simple numerical stats in `<p>` + callout stats in bold

- **Data Visualisation Admin Boxes**:
  - h3 header
  - subtitle (optional) in light grey `p.subtitle`
  - data visualisation
    - Large Icons, Progress Bars, or Tables

    

### Status Label Colors

Colors are used in both the progress bar and status labels to quickly indicate the following 4 statuses:

- Submitted (blue)
```css
#submitted-text {
  color: rgb(0, 58, 108);
  background-color: rgb(155, 225, 255);
}
```
- In Review (yellow)
```css
#review-text,
#applicant-action {
  color: rgb(204, 150, 0);
  background-color: rgb(252, 237, 140);
}
```
- Accepted (green)
```css
#accepted-text {
  color: rgb(0, 98, 24);
  background-color: rgb(155, 255, 180);
}
```
- Rejected (pink/red)
```css
#rejected-text,
#admin-action {
  color: rgb(138, 0, 25);
  background-color: rgb(252, 202, 211);
}
```


### Icons

There are currently 7 icons directly written in the markup as svg/xml code, 6 of which are currently used. The SVG icons themselves can be downloaded from the canva [Techtonica UI doc](https://www.canva.com/design/DAGdmRt2cdE/T7nD1x0sJ0mh3EP4ZyvUjA/edit) Uploads button and viewable on page 09 or from the newer canva [Techtonica](https://www.canva.com/design/DAGdcdkN9Do/kNVR3c_-YJo5xgnwXO1ZOg/edit) on page 10
