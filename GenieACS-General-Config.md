_config.json_ acts as the main configuration file and is stored in _/path_to_genieacs/config/_. In this folder there's also a backup file of the main(/default) config (_config-sample.json_). The following example shows some added options.

<pre>
{
  "DATABASE_NAME" : "genieacs",
  "MONGODB_SOCKET" : "/tmp/mongodb-27017.sock",
  "REDIS_SOCKET" : "6379",
  "CWMP_INTERFACE" : "0.0.0.0",
  "CWMP_PORT" : 7547,
  "CWMP_SSL" : false,
  "NBI_INTERFACE" : "0.0.0.0",
  "NBI_PORT" : 7557,
  "FS_INTERFACE" : "0.0.0.0",
  "FS_PORT" : 7567,
  "FS_IP" : "192.168.0.1",
  "LOG_INFORMS" : true,
  "IGNORE_XML_NAMESPACES" : true,
  "LIBXMLJS_OPTIONS" : {"recover" : true},
  "DEBUG" : true
}
</pre>

See the table for a more detailled description:

<table width="60%">
    <tr>
        <th>Parameter</td>
        <th>Description</td>
    </tr>
    <tr>
        <td>DATABASE_NAME</td>
        <td width="75%">Defines the database name under which all data is stored in MongoDB</td>
    </tr>
    <tr>
        <td>MONGODB_SOCKET</td>
        <td width="75%">Defines the MongoDB socket file path and name</td>
    </tr>
    <tr>
        <td>REDIS_SOCKET</td>
        <td width="75%">Accept connections on the specified socket, default is 6379</td>
    </tr>
    <tr>
        <td>CWMP_INTERFACE</td>
        <td width="75%">Binds <i>genieacs-cwmp</i> to specified interface. If <i>0.0.0.0</i> is chosen, it listens to all available interfaces</td>
    </tr>
    <tr>
        <td>CWMP_PORT</td>
        <td width="75%">HTTP connections to ACS are accepted on the specified socket, default is 7547</td>
    </tr>
    <tr>
        <td>CWMP_SSL</td>
        <td width="75%">If set to true, switches ACS to HTTPS mode. A valid certificate is mandatory.</td>
    </tr>
    <tr>
        <td>NBI_INTERFACE</td>
        <td width="75%">Binds <i>genieacs-nbi</i> to specified interface. If <i>0.0.0.0</i> is chosen, it listens to all available interfaces</td>
    </tr>
    <tr>
        <td>NBI_PORT</td>
        <td width="75%">API connections accepted on the specified socket, default is 7557</td>
    </tr>
    <tr>
        <td>NBI_SSL</td>
        <td width="75%">If set to true, switches the NBI to HTTPS mode. A valid certificate is mandatory.</td>
    </tr>
    <tr>
        <td>FS_INTERFACE</td>
        <td width="75%">Binds <i>genieacs-fs<i> to specified interface. If <i>0.0.0.0</i> is chosen, it listens to all available interfaces</td>
    </tr>
    <tr>
        <td>FS_PORT</td>
        <td width="75%">File transfer connections are accepted on the specified socket, default is 7567</td>
    </tr>
    <tr>
        <td>FS_IP</td>
        <td width="75%">Specifies the IP address of the file-server, is used when sending download requests to a device</td>
    </tr>
    <tr>
        <td>LOG_INFORMS</td>
        <td width="75%">Specifies if INFORM are to be logged</td>
    </tr>
    <tr>
        <td>DEBUG</td>
        <td width="75%">Boolean. Logs the request/response from the CWMP process to/from the CPE. Resulting .dump files can be found in <i>genieacs/debug</i> folder.<br><br>To activate a dump for individual devices, use the format DEBUG-&lt;device ID&gt;. As an example<br><br> <i>"DEBUG-00AA11-VDSLCPE-123456789" : true</i></td>
    </tr>
    <tr>
        <td>IGNORE_XML_NAMESPACES</td>
        <td width="75%">If set to <i>true</i>, it allows XML traversal using element local names only. This might be needed, when the genieacs-cwmp worker dies on communication from cpe to acs</td>
    </tr>
    <tr>
        <td>LIBXMLJS_OPTIONS</td>
        <td width="75%">If set to <i>true</i>, it allows parsing XML even when the charset isn't UTF8 and values contain characters like <b>�a^X*V�^R�^]�</b>. This might be needed, when the genieacs-cwmp worker shows an error like this <i>Error: PCDATA invalid Char value 29</i></td>
    </tr>
    <tr>
        <td>GPN_NEXT_LEVEL</td>
        <td width="75%">This will make the ACS fetch parameters in multiple requests which would make the CPE respond sooner for each request. Set this value to 2 if you have timeout issues with the CPE.</td>
    </tr>
    <tr>
        <td>GPV_BATCH_SIZE</td>
        <td width="75%">Defaults to 32. Set to a lower value if you encounter session timeouts with CPEs.</td>
    </tr>
    <tr>
        <td>SESSION_TIMEOUT</td>
        <td>Value in seconds. Defaults to 30. Increase this value as a last resort if you have timeout issues with your CPE. Try setting the GET_PARAMETER_NAMES_DEPTH_THRESHOLD value to 2 first, then 3 if you have to.</td>
    </tr>
</table>

Beside the aforementioned configuration parameters, the following are implemented as well. All of them are stored in <i>/pathtogenieacs/lib/config.coffee</i> and define default values if the config options are not available in config.json. Keep in mind that all those are for internal use and shouldn't be change or inserted into config.json!:
<table width="50%">
    <tr>
        <th>Parameter</td>
        <th>Description</td>
    </tr>
    <tr>
        <td>CACHE_DURATION</td>
        <td width="75%">in seconds</td>
    </tr>
    <tr>
        <td>PRESETS_CACHE_DURATION</td>
        <td width="75%">in seconds</td>
    </tr>
    <tr>
        <td>PRESETS_TIME_PADDING</td>
        <td width="75%"></td>
    </tr>
    <tr>
        <td>WORKER_RESPAWN_TIME</td>
        <td width="75%"></td>
    </tr>
    <tr>
        <td>DEVICE_ONLINE_THRESHOLD</td>
        <td width="75%"></td>
    </tr>
    <tr>
        <td>RETRY_DELAY</td>
        <td width="75%">Defines retry time delay between a non-successful operation (task) and the following try, default is 300 seconds</td>
    </tr>
</table>