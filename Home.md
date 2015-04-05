# Introduction

Just to make long story short - AccuREST is a tool for Consumer Driven Contract (CDC) development. AccuREST ships easy DSL for describing REST contracts for JVM-based applications. The contract DSL is used by AccuREST for two things:
* generating Wiremock's JSON stub definitions, allowing rapid development of the consumer side,
* generating Spock's acceptance tests for the server - to verify if your API implementation is compliant with the contract.

By using AccuREST you can move TDD to an architecture level.

# Notations

  * __Collaborator__ - a service whom your service can contact
  * __Client test__ - since your service is a client of your collaborator then the tests of your service are __client tests__
  * __Server test__ - from a your service's (client) perspective your collaborator is a server that provides a functionality thus tests of your collaborators are __server tests__

# Why?

The main purpose of this approach is to:

  - ensure that our stubs are doing exactly what the actual implementation does
  - generate acceptance test cases from stub definitions (ATDD)
  - make the stub definitions reusable

Below we depict the idea behind client and server side testing. Let's assume that for the sake
of this description that there is a _service X_ calling a _service Y_.

## Client side (service X)

During the tests you want to have a Wiremock instance up and running that simulates the service Y.
You would like to feed that instance with a proper stub definition. That stub definition would need
to be valid from the Wiremock's perspective but should also be reusable on the server side.

__Summing it up:__ On this side, in the stub definition, you can use patterns for request stubbing and you need exact
values for responses.

## Server side (service Y)

Being a service Y since you are developing your stub, you need to be sure that it's actually resembling your
concrete implementation. You can't have a situation where your stub acts in one way and your application on
production behaves in a different way.

That's why from the provided stub acceptance tests will be generated that will ensure
that your application behaves in the same way as you define in your stub.

__Summing it up:__ On this side, in the stub definition, you need exact values as request and can use patterns/methods
for response verification.