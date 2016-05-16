1.  Use local variable to hold the value of Jquery selector and use it if needed multiple times.

        //bad
        jQuery(‘#id’).css('..', ..)
        ....
        ....
        jQuery(‘#id’).html('..')

        //good
        var elem = jQuery('#id')
        elem.css('..', ..)
        ....
        ....
        elem.html('..')

2. Omit use of unnecessary if/unless. In the following cases, if statement is unnecessary

        #empty array will not execute anything
        if arr.present?
          arr.each do |obj|
            ……
          end
        end

3. Limit the usage of instance variables (specially for rails, usage only for views/partials)

4. Look for areas in a code block if it can be written compactly once you have finished coding the logic

5. Use consistent spacing (between operators, comma etc.)

6. Use consistent indentation preferably 2 spaces.

7. In Javascript,
   * `if string` is sufficient. No need for `if string != ''`
   * `if array.length` is sufficient. No need for `if array.length == 0`

8. Do not use unnecessary intermediate variables
   * In javascript

            //unnecessary usage of variable value
            function test(){
              var value = jQuery('#input-id').val();
              return value;
            }

   * In ruby

            #unnecessary usage of variable val
            def org_status(user)
              status = user.organization.status
            end

9. In ruby, prefer using `each, map, select, each_with_index` instead of `for` (preference to `map/select/reduce ` etc. if the work can be done by them)