Stlipse extends the JSP editor feature provided by the Eclipse Web Tools Platform (WTP) to add content assist and validation for Stripes tags.

## Support for _beanclass_ attribute

* Content Assist (1) : Typing the first few characters and press __Ctrl + Space__.  
![beanclass-prefix](image/beanclass_prefix.png)
* Content Assist (2) : Camel case match works as in Java editor.  
![beanclass-camelcase](image/beanclass_camelcase.png)
* Content Assist (3) : Works on __beanclass__ attribute of _any_ tags.  
![beanclass-tagfile](image/beanclass_tagfile.png)
* Hyperlink : __Cmd (or Ctrl) + Click__ to open ActionBean in Java editor.  
![beanclass-hyperlink](image/beanclass_hyperlink.png)
![submit-hyperlink](image/submit_hyperlink.png)
* Validate missing ActionBean : When the specified ActionBean is not found, it displays an error marker and annotation.  
![beanclass-validation](image/beanclass_validation.png)  
And the error is reported in the Marker or Problem view as well.  
![beanclass-marker-view](image/beanclass_marker_view.png)
* Quick Fix to create the missing ActinBean : Works both in JSP editor and Marker/Problem view.  
![beanclass-quickfix](image/beanclass_quickfix.png)

## Content Assist and Validation for various Stripes tags

By default, Stlipse recognizes _stripes_, _ss_ and _sd_ as the prefix of Stripes tags. If you chose different prefix, you need to add it to the __Tag prefixes__ setting in the Stlipse preference pane.

![preference-tag-prefix](image/preference_tag_prefix.png)

### Auto-complete ActionBean properties

* __name__ attribute auto-completion works in the following Stripes tags: _checkbox_, _file_, _hidden_, _label_, _password_, _radio_, _select_, _text_, _textarea_ and _param_. Note that only writable properties are listed.  
![input-content-assist-1](image/input_content_assist_1.png)
![input-content-assist-1](image/input_content_assist_2.png)
* In _label_ tag, auto-complete also works for the __for__ attribute and readonly properties are included in the list.  
![input-content-assist-1](image/input_content_assist_3.png)
* If the property specified for the __name__ attribute is readonly, Stlipse raises a warning (this validation ignores _label_ tag).  
![name-warning](image/name_warning.png)

### Auto-complete events

* Event name auto-completion works for __event__ attribute of _link_ and _url_ tags and __name__ attribute of _submit_ and _image_ tags.  
![event-completion](image/event_completion.png)
* If the event handler does not exist and the default handler is not defined, Stlipse raises a warning.  
![event-validation](image/event_validation.png)