# Contributing to NaijaAPI

Thank you for your interest in contributing to this project! This document provides guidelines for contributing to the NaijaAPI repository.


## How to Contribute

There are several ways you can contribute to this project:

1. Add new APIs
2. Update existing API information
3. Report broken or inactive APIs
4. Improve documentation
5. Fix typos or formatting issues


## Adding a New API

Before submitting a new API, please ensure:

1. The API is related to Nigeria (Nigerian services, data, or infrastructure)
2. The API is publicly accessible (either free or commercial)
3. The API has public documentation
4. The API is currently active and functional
5. The API is not already listed in the repository


## Submission Guidelines

### Information Required

When adding a new API, please provide the following information:

- **API Name**: Official name of the API
- **URL**: Link to the official API documentation or homepage
- **Description**: Brief description of what the API does (keep it concise, under 100 characters if possible)
- **Auth**: Authentication method (None, API Key, OAuth, Bearer Token, etc.)
- **HTTPS**: Does the API support HTTPS? (Yes/No)
- **Category**: Which category does it belong to? (see existing categories in README)
- **Status**: Is the API currently active and working? (Active/Inactive/Unknown)
- **Additional Info**: Any relevant details like pricing, rate limits, special features


### Format

APIs should be added to the appropriate category table in README.md using this format:

```markdown
| [API Name](https://api-url.com) | Brief description of what it does | Auth Type | Yes/No | Active |
```


## Pull Request Process

1. **Fork the repository** to your own GitHub account

2. **Clone your fork** to your local machine:
   ```bash
   git clone https://github.com/Kingo0000/NaijaAPI.git
   ```

3. **Create a new branch** for your changes:
   ```bash
   git checkout -b add-new-api
   ```

4. **Make your changes** to the README.md file:
   - Add the API to the appropriate category
   - Keep the table formatting consistent
   - Maintain alphabetical order within each category
   - Ensure all links are working

5. **Test your changes**:
   - Verify all URLs are correct and accessible
   - Check that table formatting is not broken
   - Preview the markdown to ensure it renders correctly

6. **Commit your changes**:
   ```bash
   git add README.md
   git commit -m "Add [API Name] to [Category] section"
   ```

7. **Push to your fork**:
   ```bash
   git push origin add-new-api
   ```

8. **Create a Pull Request**:
   - Go to the original repository on GitHub
   - Click "New Pull Request"
   - Select your branch
   - Provide a clear title and description of your changes
   - Submit the pull request


## Pull Request Title Format

Use one of these prefixes for your PR title:

- `Add:` When adding a new API
- `Update:` When updating existing API information
- `Remove:` When removing an inactive API
- `Fix:` When fixing errors or broken links
- `Docs:` When improving documentation

Examples:
- `Add: Busha Cryptocurrency API to Cryptocurrency section`
- `Update: Paystack fee structure in Payment Processors`
- `Fix: Broken link for Nigerian Banks API`


## Reporting Issues

If you find any of the following, please open an issue:

- Broken or dead links
- Inactive or deprecated APIs
- Incorrect information
- Missing categories that should be added

When reporting an issue, please provide:
- Clear description of the problem
- Which API is affected (if applicable)
- Any relevant links or screenshots


## Code of Conduct

### Our Standards

- Be respectful and inclusive
- Welcome newcomers and help them learn



### Unacceptable Behavior

- Harassment, discrimination, or offensive comments
- Trolling or personal attacks
- Publishing others' private information
- Spam or promotional content unrelated to Nigerian APIs


## Quality Standards

To maintain the quality of this repository:

1. **Accuracy**: All information must be accurate and up-to-date
2. **Relevance**: APIs must be related to Nigeria
3. **Accessibility**: APIs must be publicly accessible
4. **Documentation**: APIs must have public documentation
5. **Functionality**: APIs should be tested and confirmed working before submission


## Need Help?

If you have questions about contributing:

1. Check existing issues and pull requests
2. Read this contributing guide thoroughly
3. Open a new issue with the `question` label
4. Be patient and respectful when asking for help



## License

By contributing to this project, you agree that your contributions will be licensed under the MIT License.


Thank you for contributing to NaijaAPIs project and helping to build a valuable resource for the Nigerian tech community!