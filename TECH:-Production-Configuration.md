The production site lives at SiteGround.com. This page documents what code needed to be customized to make the application work there. The code stored here at GitHub is for my localhost.

## Database
This connection is defined in **/config/db.php**, as a PHP array.

`return [
    'class' => 'yii\db\Connection',
    'dsn' => 'mysql:host=localhost;dbname=xxxxx',
    'username' => 'xxxxx',
    'password' => 'xxxxx',
    'charset' => 'utf8',
];`

## Email
Email is sent through the Google SMTP relay for BCM's non-profit Google account. The configuration is in **/config/web.php**, as part of the _$config_ array.

`        'mailer' => [
            'class' => 'yii\swiftmailer\Mailer',
            'useFileTransport' => false,
            'transport' => [
                'class' => 'Swift_SmtpTransport',
                'encryption' => 'tls',
                'host' => 'smtp-relay.gmail.com',
                'port' => '25',
                'username' => 'xxxxx',
                'password' => 'xxxxx',
            ]
`

## Public Web Root
The default public web folder for Yii is "web", so that is reflected in my localhost setup and in this code. At SiteGround, it needs to be called "public_html", with identical contents.