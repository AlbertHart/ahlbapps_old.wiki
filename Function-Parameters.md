osmd_transpose is executed with a single call to transpose_xml(parameters, xml_string_in)

`new_xml_string = transpose_xml(parameters, xml_string_in)`

`// parameters used:
    // transpose_key e.g. "Bb"`
    `// transpose_direction - "up" or "down" (uses closest if not set)`
    `// song_name - not currently used`
    `// show_output - true to show all console.logs`
    `// xml_string_in is the ascii MusicXML data to be transposed.`

`// returned value - asxcii MusicXML transposed.`

sample usage:

`var parameters = {transpose_key: "C#", transpose_dirction: "closest", song_name: "All the Things You Are", show_output: false};

new_xml_string = transpose_xml(parameters, xml_string_in)`
