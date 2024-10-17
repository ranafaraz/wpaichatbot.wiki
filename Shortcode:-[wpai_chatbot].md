
## Advanced Settings
You can tweak the AI model’s behavior by adjusting the following parameters:
- **Temperature**: Controls randomness. A higher temperature generates more creative responses, while a lower temperature generates more focused responses.
- **Max Tokens**: Sets the maximum length of the AI's response.
- **Personality Modes**: Switch between different chatbot personalities, such as formal, casual, or professional.

## Multi-Language Support

WPAIChatBot supports multiple languages. Use the WordPress translation system to add or customize language support for your website.

### Localization
To translate the plugin, create `.po` and `.mo` files for your language and place them in the `/languages/` directory.

## Development

### Prerequisites
- WordPress 5.5 or higher
- PHP 7.2 or higher
- OpenAI API key (available at [OpenAI](https://beta.openai.com/))

### Running Locally

To run the plugin locally:
1. Clone this repository:
    ```
    git clone https://github.com/ranafaraz/wpaichatbot.git
    ```
2. Install dependencies:
    ```
    composer install
    ```
3. Copy the plugin folder to your WordPress installation's `wp-content/plugins/` directory.
4. Activate the plugin from the WordPress dashboard.

### Docker Development (Optional)

You can use Docker to spin up a local environment:
1. Run the following command in the root directory:
    ```
    docker-compose up --build
    ```
2. Access WordPress at `http://localhost:8000`.

## Testing

Unit tests are written using PHPUnit. To run the tests:

1. Install PHPUnit:
    ```
    composer install
    ```
2. Run the tests:
    ```
    ./vendor/bin/phpunit
    ```

## Roadmap

Planned enhancements for future releases:
- Voice input using Web Speech API for interactive voice-chat.
- Chat history management for persistent sessions.
- Improved AI model customization options.
- Enhanced mobile UI experience.
- More chatbot "modes" (e.g., Q&A mode, assistant mode, etc.).

## Contributing

Contributions are welcome! Please submit a pull request or raise an issue for any bug fixes, feature requests, or improvements. Before submitting, make sure to:
- Fork the repository.
- Create a new branch (`feature/my-new-feature`).
- Commit your changes.
- Push to the branch.
- Submit a pull request.

## Author

This plugin was created and is maintained by:

**Rana Faraz**  
- GitHub: [@ranafaraz](https://github.com/ranafaraz)  
- Email: [ranafarazahmed@gmail.com]  
- LinkedIn: [Rana Faraz](https://www.linkedin.com/in/ranafarazahmed/)

## License

This plugin is licensed under the MIT License. See the [LICENSE](https://github.com/ranafaraz/wpaichatbot/blob/main/LICENSE) file for more details.
