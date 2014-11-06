facebook style
	display: inline-block !important;
	width: auto !important;

function
add_action( 'new_to_publish', 'tweetImage' );
add_action( 'pending_to_publish', 'tweetImage' );
add_action( 'draft_to_publish', 'tweetImage' );
add_action( 'auto-draft_to_publish', 'tweetImage' );
add_action( 'future_to_publish', 'tweetImage' );
add_action( 'private_to_publish', 'tweetImage' );