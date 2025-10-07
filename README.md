
# Without page submit Pass page items(P35_DO_ID) value to another page in oracle apex through ajax callback

This guide demonstrates how to implement an **AJAX-based page redirect** in Oracle APEX that:
- Calls a server-side PL/SQL process.
- Passes dynamic page item values (`DO_ID`, `MOU_ID`, `PRINT_FORMAT`).
- Generates a secure APEX URL.
- Opens the target page **in a new browser tab**.


## 🧩 Overview

When the **Print** button is clicked:
1. A JavaScript function (`PRINT()`) is executed.
2. The function sends page item values to a named APEX AJAX process (`PRINT`).
3. The PL/SQL process generates a secure page URL with parameters.
4. The returned URL is opened in a **new tab** for printing.

---


## ⚙️ JavaScript Function

Add this function to your page (under **Page > JavaScript > Function and Global Variable Declaration**):

```js
function PRINT() {
    var tokenId = $v("P41_DO_ID");
    var mouId = $v("P41_MOU_ID");
    var printFormat = $v("P41_PRINT_FORMAT");

    console.log("Token ID:", tokenId);
    console.log("MOU ID:", mouId);
    console.log("Print Format:", printFormat);

    if (tokenId) {
        apex.server.process("PRINT", {
            x01: tokenId,
            x02: mouId,
            x03: printFormat
        }, {
            dataType: 'text',
            success: function(pData) {
                console.log("Server response:", pData);

                if (pData.startsWith('ERROR')) {
                    apex.message.showErrors([{
                        type: "error",
                        location: "page",
                        message: pData
                    }]);
                } else {
                    // ✅ Open in new tab
                    window.open(pData, "_blank");
                }
            },
            error: function(xhr, status, error) {
                console.log("AJAX Error:", status, error);
                apex.message.showErrors([{
                    type: "error",
                    location: "page",
                    message: "AJAX Error: " + error
                }]);
            }
        });
    } else {
        apex.message.showPageSuccess("Please select a valid record first");
    }
}

```

# Page Processing → AJAX Callbacks → Add Process (PRINT)

```js
    DECLARE
        v_url VARCHAR2(4000);
    BEGIN
        v_url := APEX_UTIL.PREPARE_URL(
            p_url => 'f?p=' || :GET_APP_ID || ':34:' || :APP_SESSION
                    || ':::35:P35_DO_ID,P35_MOU,P35_PRINT_FORMAT:'
                    || apex_application.g_x01 || ',' || apex_application.g_x02 || ',' || apex_application.g_x03,
            p_checksum_type => 'SESSION'
        );

        htp.p(v_url);
    END;

```


 # Thank you
 ## Sanjay Sikder

 You can connect with me on [LinkedIn](https://www.linkedin.com/in/sanjay-sikder/)!
