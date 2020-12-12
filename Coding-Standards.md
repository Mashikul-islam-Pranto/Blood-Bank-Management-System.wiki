### **Coding Standards: (PHP)**

Some parts of the WordPress code structure for PHP markup are inconsistent in their style. WordPress is working to gradually improve this by helping users maintain a consistent style so the code can become clean and easy to read at a glance.

### PHP

### **Single and Double Quotes:**
Single and double quotes are using when it is appropriate. Evaluating anything in the string, using single quotes.

**Example:**
echo '<a href="/static/link" title="Yeah yeah!">Link name</a>';
echo "<a href='$link' title='$linktitle'>$linkname</a>";

