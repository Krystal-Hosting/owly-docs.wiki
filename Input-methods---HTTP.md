HTTP input is via a RESTful API, which can be found at: https://app.owly.uk/api

## PHP (cURL)

	<?php
	
	// Get cURL resource
	$ch = curl_init();
	
	// Set url
	curl_setopt($ch, CURLOPT_URL, 'https://app.owly.uk:443/api/input/mqtt?topic=device_username/topic');
	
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
