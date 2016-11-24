I've compared m8rscript performance with several other ESP8266 scripting languages. I'm using the following timing script. This one is written in m8rscript. It's been modified appropriately for each language.

	//
	// Timing test
	//

	var a = [ ];
	var n = 200;

	var startTime = Date.now();

	for (var i = 0; i < n; ++i) {
	    for (var j = 0; j < n; ++j) {
	        var f = 1.5;
	        a[j] = 1.5 * j * (j + 1) / 2;
	    }
	}

	var t = Date.now() - startTime;
	Serial.print("Run time: " + (t * 1000.) + "ms\n");

Perf for m8rscript is currently 1695ms.