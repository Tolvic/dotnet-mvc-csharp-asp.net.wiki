When you modify a method, you take ownership of that method and should leave it in a better state than you found it:
* Update to the latest version of any code/ components/ services (e.g. frameworks, utilities). Thought needs to be given to the impact in updating environments when using any newer frameworks.
* Ensure that unit test coverage is sufficient.
* Ensure that the method is readable and not just the lines that you have added/modified.
* Ensure that any coding/security standards are adhered to throughout the entire method.
* Ensure any unused, unreachable or commented out code is deleted.
* Ensure any unused database entries are deleted.
* Ensure that any components that are no longer referenced are removed along with any associated tests - (the old version will still be recoverable from version control history).

# Further Information
## Related Articles
[SOLID Principle](https://github.com/Tolvic/dotnet-mvc-csharp-asp.net/wiki/SOLID-Principle)

## Useful Resources
* [Martin Fowler's Opportunistic Refactoring](https://martinfowler.com/bliki/OpportunisticRefactoring.html)