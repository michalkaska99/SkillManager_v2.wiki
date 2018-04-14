# Instructions for successful gadget install

1. Upload gadget files to UCCX SFTP 3rdpartygdget repository into new directory "Skillmanager":
      - SkillManager.xml
      - Skillmanager.js
      - Skillmanager.css
      - include.js
      - config.js
      - animate.min.css

2. Upload bootstrap css file to UCCX SFTP 3rdpartygadget repository into directory "Skillmanager/bs/css":
      - bootstrap.min.css

3. Upload bootstrap js file to UCCX SFTP 3rdpartygadget repository into directory "skillmanager/bs/js":
      - popper.min.js
      - bootstrap.min.js

4. Edit config.js file to include correct dministratot name/password and server IP and include full path to file animate.min.js

5. Open Finnesse administration portal. Under supervisor section, paste following xml paragraph:
 
      `<tab>`
                `<id>skillManager</id>`
                <label>skillManager</label>
                <columns>
                    <column>
                        <gadgets>
                            <gadget>/3rdpartygadget/files/mkaska-skillmanager/SkillManager.xml</gadget>
                        </gadgets>
                    </column>
                </columns>
            </tab>`



