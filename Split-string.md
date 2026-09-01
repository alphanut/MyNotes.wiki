```
// Function to split a string by a single-character delimiter
std::vector<std::string> splitString(const std::string& input, char delimiter)
{
	std::vector<std::string> tokens;
	std::stringstream ss(input);
	std::string item;

	while (std::getline(ss, item, delimiter))
	{
		tokens.push_back(item); // Keep empty tokens if delimiter repeats
	}

	return tokens;
}
```