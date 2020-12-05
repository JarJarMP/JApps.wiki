Reading material
https://www.geeksforgeeks.org/nosql-data-architecture-patterns/
https://livebook.manning.com/book/making-sense-of-nosql/chapter-4/8


====
Jorgi concept for Notes 12/4/2020:
  - users_viewer // [Pisti, Mari, Gizi]
  - users_editor // [Pisti, Mari, Gizi]
  - search
    - general search function
    - to be added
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