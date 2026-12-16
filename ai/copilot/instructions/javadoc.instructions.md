---
applyTo: '**/*.java'
description: Javadoc rules for Java source files.
---

# Javadoc Rules

## Placement

- Write Javadoc only on class, interface, enum, record, constructor, and methods.
- Write Javadoc for all constructor and method definitions including private, package-private and protected ones.
- Do not write Javadoc for `Override` methods, if the superclass or interface already provides it.
- Do not write Javadoc on fields or properties.
- Do not write any comments inside a method body.
- Put the Javadoc above all annotations.

## Content

- Use Eclipse style.
- Write one or two sentences. One line is best.
- Write all text in ASD-STE100 Simplified Technical English.
- Tell the main purpose of the element. Do not describe the implementation details, for example the code logic, branches, or internal workings.
- Add a `@param` description for each parameter.
- Add a `@return` description for the return value if the method returns something.
- Add a `@throws` description for each declared or documented exception.
- Use `{@link JavaType}` to refer to Java types.

## Existing Javadoc

- Do not change Javadoc that is already there.
- Change it only if it is wrong or has spelling errors.

## Example

```java
/**
 * Creates a {@link Connection} to the {@link Vehicle}.
 *
 * @param vehicle instance of {@link Vehicle} to connect to
 * @param timeout instance of {@link Duration} with the maximum time to wait for a response
 * @return instance of {@link Connection}&lt;{@link Vehicle}&gt;
 * @throws ConnectionException if the vehicle does not respond in time
 */
@Bean
Connection<Vehicle> vehicleConnection(Vehicle vehicle, Duration timeout) throws ConnectionException {
```
