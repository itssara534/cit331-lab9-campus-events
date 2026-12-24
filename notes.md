# Lab 9 notes

## Task 1: arrays
1. What does unset() leave behind in the keys of an indexed array? It removes only that element and leaves the other keys unchanged, so there is a gap. After unset($event["tags"][1]) the remaining keys are 0 and 2. unset does not renumber; array_values() gives a clean list again.
2. Why did array_filter print keys 2, 3, 4? How do I get a fresh list? array_filter keeps the original keys of the elements it keeps. The events with 50 or more seats are at positions 2, 3 and 4, so those keys stay. Wrapping the result in array_values() renumbers it from 0.
3. What is the PHP equivalent of JavaScript's map, filter and reduce? array_map, array_filter and array_reduce. They are functions that take the callback and the array as arguments, not methods of the array.
4. What does usort need as its second argument, and what does <=> return? It needs a comparison function that takes two elements. The spaceship operator <=> returns -1 if the left side is smaller, 0 if they are equal and 1 if the left side is larger.
5. Why is an array of records the same shape as JSON? A list of associative arrays is exactly a JSON array of objects. json_decode with true gives that shape and json_encode turns it back into text.

## Task 2: storage
1. What does LOCK_EX do and why does a web application need it? It puts an exclusive lock on the file while it is being written, so no other request can write at the same moment. A web server handles many visitors at once, so without the lock two writes could mix and damage the file.
2. What does loadEvents return when the file is damaged? Why not let the error show? It returns an empty list. The page keeps working instead of crashing, and visitors do not see a raw PHP error that can reveal file paths.
3. Why is the data folder blocked with .htaccess? Anyone who guesses data/events.json could download all the data. Require all denied makes Apache answer 403, while PHP can still read the file from disk.
4. What did the test page print for each row? Events before 6, next id 7, saved yes, events while the temporary one exists 7, findEvent found it yes, restored yes, events after restoring 6.
5. What would happen to the data if two visitors saved at the same instant without a lock? Both would read the same old list and each write back their own version, so one event would be lost, or the two writes could mix and leave a broken JSON file.

## Task 3: list
| Address | Events shown |
|---|---|
| category=Workshop | 2 |
| when=upcoming | 4 |
| when=past | 2 |
| q=lab | 3 |
| category=Talk&when=past | 0 |

1. What does `use ($category, $when, $q, $today)` do in the filter function? A PHP anonymous function cannot see variables from outside by itself. use passes those four variables into the function so the filter can use them.
2. Why is the date compared as a string ("2027-01-12" < "2027-02-01") and why does this work? ISO dates have a fixed length and the biggest unit first (year, month, day), so alphabetical order is the same as date order.
3. Why are the flash messages looked up in an array instead of printed? Only known keys map to fixed text, so a visitor cannot make the page print their own text. An unknown msg gives no message at all.
4. Which array functions calculate the statistics? array_sum with array_column for the seats, array_filter and count for the upcoming events, and array_count_values for the categories.
5. What could go wrong if the code printed $_GET["msg"] directly? A link like events.php?msg=<script>... would run the attacker's script in the visitor's browser (an XSS attack).

## Task 4: add
1. What is Post-Redirect-Get and which problem does it solve? After a successful POST the server redirects to a normal GET page. Pressing F5 then only repeats the harmless GET, so the form is not resubmitted and the event is not saved twice.
2. Which function validated the seats? What does it return for "ten"? filter_var with FILTER_VALIDATE_INT and a range of 1 to 500. For "ten" it returns false.
3. How is the date validated (two checks)? First createFromFormat must parse it as Y-m-d, then formatting it back must give the same text, which catches impossible dates like 2027-02-31. After that it is also checked that the date is not in the past.
4. What was the message when I changed the category value in DevTools? "Choose a category from the list." in_array with the CATEGORIES list and strict mode refuses any value that is not on the list.
5. Where should text be escaped: when it is saved or when it is printed? When it is printed. The data stays as the user wrote it, and each output (HTML, CSV, JSON) escapes it in the way that output needs.

## Task 5: delete and export
| Address | Status | What the page shows |
|---|---|---|
| events.php | 200 | The events list |
| delete.php (typed in the address bar) | 405 | "405 Method Not Allowed: use the Delete button on the events page." |
| nonexistent.php | 404 | The server's Not Found page |
| data/events.json | 403 | Forbidden |
| export.php | 200 | The browser downloads events-(date).csv |

1. Why must delete use POST? Links (GET) can be prefetched by browsers, followed by crawlers or triggered from another page, which could delete data by accident or on purpose. POST needs a real form submission.
2. What do the two headers in export.php do? Content-Type text/csv tells the browser what kind of data it is. Content-Disposition attachment with a filename makes the browser download it as a file instead of showing it.
3. Why does delete.php use basename() before unlink()? basename removes any folder part such as ../ from the stored name, so unlink can only delete a file inside the uploads folder.
4. What does fputcsv do for a value that contains a comma? It puts the value in double quotes (and doubles any quotes inside it), so it stays in one cell.
## Task 6: upload
| Test | Result |
|---|---|
| Normal PNG | Accepted, thumbnail shown in the list, saved with a random name such as a3f9c0d2e41b7788.png |
| File over 1 MB | "The poster must be smaller than 1 MB." Nothing saved |
| fake.jpg (really text) | "The poster must be a real JPG, PNG or WEBP image." Nothing saved |
| shell.png (really PHP) | Same message, refused. Nothing saved |

1. Why is the real type checked with finfo and not with the file name or the browser's type? The file name and the browser's type come from the visitor and can be faked. finfo reads the real content of the file to find its true type.
2. Why does the file get a random name? It stops name tricks (like ../ or shell.php.jpg), prevents one upload from overwriting another and makes the name impossible to guess.
3. What does .htaccess in uploads protect against? It refuses to run PHP files from that folder, even if one slipped through, and Options -Indexes stops anyone from listing the folder.
4. Which PHP settings limit upload size? upload_max_filesize (the largest single file) and post_max_size (the whole request) in php.ini.
## Task 7: attack table
| # | What I did | What happened | Code that stopped it |
|---|---|---|---|
| 1 | Added an event with the title <img src=x onerror=alert(1)> | Shown as text in the list, no alert | e() (htmlspecialchars) when printing |
| 2 | Opened events.php?q=<script>alert(1)</script> | The text appears in the search box, nothing runs | e($q) in the input value |
| 3 | Typed delete.php in the address bar | 405 message, no data changed | The REQUEST_METHOD !== "POST" check in delete.php |
| 4 | Sent id=abc to delete.php with the form | Redirect with "That event does not exist.", no data changed | filter_var FILTER_VALIDATE_INT and the findEvent null check |
| 5 | Uploaded a 2 MB image | Size message, nothing saved | The $file["size"] > 1_000_000 check in add.php |
| 6 | Uploaded a text file renamed to .png | "must be a real JPG, PNG or WEBP image", nothing saved | finfo and getimagesize in add.php |
| 7 | Opened data/events.json and uploads/ in the browser | 403 Forbidden, no directory listing | data/.htaccess (Require all denied) and uploads/.htaccess (Options -Indexes) |
| 8 | Opened api/events.php?id=1%20OR%201=1 | 404 and the JSON {"error":"Event not found"} | filter_var FILTER_VALIDATE_INT returns false, so no event is found |

Something I would still improve (hint: CSRF tokens for forms, login for the admin pages, a real database): I would add a login so only admins can add and delete events, CSRF tokens on the forms, and replace the JSON file with a real MySQL database.

