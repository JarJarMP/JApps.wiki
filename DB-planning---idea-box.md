- PhoneBooks 
  - id: uniqe-id 
  - name: string 
  - users 
    - viewer // [Pisti, Mari, Gizi] 
    - editor // [Pisti, Mari, Gizi] 
    - creator // [Pisti || Mari || Gizi] not editable info 
  - items 
    - item 
      - id: uniqe-id 
      - name: string 
      - description: string 
      - phone: string 
      - email: string 
      - deleted: date --> additional view 
      - favourite: boolean --> additional view 
      - lockedForEditing: string: user.name || null 
- Notes 
  - users 
    - viewer // [Pisti, Mari, Gizi] 
    - editor // [Pisti, Mari, Gizi] 
    - creator // [Pisti || Mari || Gizi] not editable info 
  - item 
    - id: uniqe-id 
    - title: string // optional if not filled, first line is displayed (maybe chopped) 
    - content: html editor - formatted text - mini rich text editor 
    - tags: [ tag-id-1, tag-id-2 ] 
    - pinned: boolean 
    - archived: date --> additional view 
    - deleted: date --> additional view 
    - lockedForEditing: string: user.name || null 
    - lastModifiedDate: date 
    - lastModifiedBy: string: user.name 
    - dragndropOrder: number // auto increase 
- Diary 
  - id: uniqe-id 
  - name: string 
  - users 
    - viewer // [Pisti, Mari, Gizi] 
    - editor // [Pisti, Mari, Gizi] 
    - creator // [Pisti || Mari || Gizi] not editable info 
  - items 
    - item 
      - id: date 
      - title: string // optional if not filled, first line is displayed (maybe chopped) 
      - content: html editor - formatted text - mini rich text editor 
      - tags: [ tag-id-1, tag-id-2 ] 
      - lockedForEditing: string: user.name || null 
      - lastModifiedDate: date 
      - lastModifiedBy: string: user.name 
- UserProfiles 
  - user 
    - name [Pisti || Mari || Gizi] (uniqe) 
    - pw 
  - application 
    - theme [light || dark || ..] // comes from config 
    - language [en || hu || in || tr || de || fr || es || it || hr || ..] // comes from config 
  - layouts 
    - phonebooks [grid || list] // comes from config 
    - notes [row || grid || list || asymmetricGridRowColumn || leftsidelistwithrightsideditor || ..] // comes from config 
    - diaries [single || multi ] // multi = the owner of the diaries can see all the entries from all their diaries for the selected time interval  
  - tags 
    - notes: [ 
      - { 
        - id: uniqe-id, 
        - name: car, 
        - color: #222222 
      - }, 
      - .. 
    - ] 
    - diaries: [ 
      - { 
        - id: uniqe-id, 
        - name: running, 
        - color: #222222 
      - }, 
      - .. 
    - ]  




======  
Last planning session's result:
- PhoneBooks
  - id: uniqe-id
  - name: string
  - users
    - viewer // [Pisti, Mari, Gizi]
    - editor // [Pisti, Mari, Gizi]
    - creator // [Pisti || Mari || Gizi] not editable info
  - items
    - item
      - id: uniqe-id
      - name: string
      - description: string
      - phone: string
      - email: string
      - deleted: date --> additional view
      - favourite: boolean --> additional view
      - lockedForEditing: string: user.name || null
- Notes
  - users
    - viewer // [Pisti, Mari, Gizi]
    - editor // [Pisti, Mari, Gizi]
    - creator // [Pisti || Mari || Gizi] not editable info
  - item
    - id: uniqe-id
    - title: string // optional if not filled, first line is displayed (maybe chopped)
    - content: html editor - formatted text - mini rich text editor
    - tags: [apple, banana, ..]
    - pinned: boolean
    - archived: date --> additional view
    - deleted: date --> additional view
    - lockedForEditing: string: user.name || null
    - lastModifiedDate: date
    - lastModifiedBy: string: user.name
    - dragndropOrder: number // auto increase
- UserProfiles
  - user
    - name [Pisti || Mari || Gizi] (uniqe)
    - pw
  - application
    - theme // [light, dark]
    - language // [en || hu || in || tr || de || fr || es || it || hr || ..]
  - layout
    - phonebook // [grid, list]
    - notes // [row, grid, list, asymmetricGridRowColumn, leftsidelistwithrightsideditor etc]

====================================  
Reading material  
https://www.geeksforgeeks.org/nosql-data-architecture-patterns/  
https://livebook.manning.com/book/making-sense-of-nosql/chapter-4/8  


====  
Jorgi concept for Notes 12/4/2020:  
  - users_viewer // [Pisti, Mari, Gizi]
    - to be added
  - users_editor // [Pisti, Mari, Gizi]
  - search
    - general search function
  - items
    - item
      - users_viewer // [Pisti, Mari, Gizi]
      - users_editor // [Pisti, Mari, Gizi]
      - content
      - date
  - Note doc
    - title
      - first row?(mac like)
    - urgent (?)
      - icon
      - changes order
    - tag (?)
      - tag filtering (shopping/personal)
    - pinned
    - category
      - for filtering (shopping/personal)
      - category doc
        - name
        - color
    - isDrawing(?)
    - archived
      - y/n
      - date
    - deleted
      - y/n
      - date
    - Notification
      - date, type (alert popup in browser,email)
      - repeating
        - ...
    - noteContent(html,md?)
      - has to printed with formatting
        - I find it complex to handle with a new solution
        - bold,italic,letter size, title type etc.
        - list types (checkbox, todo, )
        - image info tag(?) (attachment)
        - (?)
          - table
          - emoji/icon
    - last modified
      - Date
      - user id
    - shared with
      - user id: "123", role:"editor"Layout doc
    - layout name
    - asc/desc
    - orderedby (single field, multiple field?)
      - fieldName(?) (date, title, huf/eur)
    - desc/asc



======  
User
  - id
  - name
  - pw

Settings
  - users
    - layout
    - ...
  - small_apps
    - privacy_defaults
      - private // [diary]
      - public // [notes, car, home]

Diary
  - users_viewer // [Pisti, Mari, Gizi]
  - users_editor // [Pisti, Mari, Gizi]
  - items
    - item
      - users_viewer // [Pisti, Mari, Gizi]
      - users_editor // [Pisti, Mari, Gizi]
      - content
      - date
 
Notes
  - users_viewer // [Pisti, Mari, Gizi]
  - users_editor // [Pisti, Mari, Gizi]
  - items
    - item
      - users_viewer // [Pisti, Mari, Gizi]
      - users_editor // [Pisti, Mari, Gizi]
      - content
      - date
 
Small_App_234
  - users_viewer // [Pisti, Mari, Gizi]
  - users_editor // [Pisti, Mari, Gizi]
  - items
    - item
      - users_viewer // [Pisti, Mari, Gizi]
      - users_editor // [Pisti, Mari, Gizi]
      - data_1
      - data_2
      - data_3
      ..