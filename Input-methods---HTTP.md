HTTP input is via a RESTful API, which can be found at: POST https://app.owly.uk/api/input/mqtt

## cURL (via command line)
With cURL you must create a HTTP auth header manually by encoding your input user username and input user password in the following format: username:password - **This is a standard HTTP Basic authentication header.**

	curl -X "POST" "https://app.owly.uk/api/input/mqtt?topic=device_username/topic" \
		-H "Authorization: Basic BASE64_ENCODED_AUTH_STRING" \
		-H "Content-Type: text/plain" \
		-d "67"


## PHP (cURL)

	<?php
	
	// Get cURL resource
	$ch = curl_init();
	
	// Set url
	curl_setopt($ch, CURLOPT_URL, 'https://app.owly.uk/api/input/mqtt?topic=device_username/topic');
	
	// Set method
	curl_setopt($ch, CURLOPT_CUSTOMREQUEST, 'POST');
	
	// Set options
	curl_setopt($ch, CURLOPT_RETURNTRANSFER, 1);
	
	// Set headers
	curl_setopt($ch, CURLOPT_HTTPHEADER, [
	  "Authorization: Basic " . base64_encode("inputuser_username" . ":" . "inputuser_password"),
	  "Content-Type: text/plain",
	 ]
	);

	// Create body
	$body = '67'; // Change to your value to send to Owly.
	
	// Set body
	curl_setopt($ch, CURLOPT_POST, 1);
	curl_setopt($ch, CURLOPT_POSTFIELDS, $body);
	
	// Send the request & save response to $resp
	$resp = curl_exec($ch);
	
	if(!$resp) {
	  die('Error: "' . curl_error($ch) . '" - Code: ' . curl_errno($ch));
	} else {
	  // 201 Created means the data was accepted successfully.
	  echo "Response HTTP Status Code : " . curl_getinfo($ch, CURLINFO_HTTP_CODE);
	  echo "\nResponse HTTP Body : " . $resp;
	}
	
	// Close request to clear up some resources
	curl_close($ch);

## JavaScript (jQuery)	
	jQuery.ajax({
	    url: "https://app.owly.uk/api/input/mqtt?" + jQuery.param({
	        "topic": "device_username/topic",
	    }),
	    type: "POST",
	    headers: {
	        "Authorization": "Basic BASE64_ENCODED_AUTH_STRING",
	        "Content-Type": "text/plain",
	    },
	    processData: false,
	    data: "67",
	})
	.done(function(data, textStatus, jqXHR) {
	    console.log("HTTP Request Succeeded: " + jqXHR.status);
	    console.log(data);
	})
	.fail(function(jqXHR, textStatus, errorThrown) {
	    console.log("HTTP Request Failed");
	})
	.always(function() {
	    /* ... */
	});


## Raw HTTP Request
This example is mostly for reference

	POST /api/input/mqtt?topic=device_username/topic HTTP/1.1
	Content-Type: text/plain
	Authorization: Basic BASE64_ENCODED_AUTH_STRING
	Host: app.owly.uk
	Connection: close
	Content-Length: 2
	
	67