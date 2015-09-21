You may create a settings file within the RegExTractor directory. Name this file "debugsettings.config". For the moment this file is for debug purpose only.

    <?xml version="1.0" encoding="utf-8"?>
    <configuration>
      <configSections>
        <sectionGroup name="userSettings" type="System.Configuration.UserSettingsGroup">
          <section name="RegExTractor.Properties.Settings" type="System.Configuration.ClientSettingsSection" />
        </sectionGroup>
      </configSections>
      <userSettings>
       <RegExTractor.Properties.Settings>
          <setting name="MaxAsyncFileIteratorThreads" serializeAs="String">
            <value>4</value>
          </setting>
        </RegExTractor.Properties.Settings>
      </userSettings>
    </configuration>