1. Incident Summary:
Ariane 5 Flight 501 has a failure occured on June 4, 1996.
The Ariane 5 rocket experienced a failure during the launch due to software error in its an unprotected integer overflow in reused Ariane 4 code caused loss of guidance data, leading the rocket to veer off course and self‑destruct.
The Incident resulted in the loss of the rocket and loss exceeding US$370 million.
2. Root Technical Cause:
The Failure of Ariane 5 cause by a software error during the conversion of 64-bit floating point value into in a 16-bit signed integer. also the value exceeded the range that could be need by the smaller integer type.
3. Violated Software Attributes & Ethics:
Maintainability - Reuse of the software from earlier rocket system without validating suitability contributed to the failure.
Dependability - The software failed to launch beacuse it perform reliability during rockets operatiton.
Acm-IEE code off ethics - The engineers should prioritize public safety and avoid causing harm and need to ensure the software is tested before deployment.
4. Preventive Controls:
First is need input validation and range checking they should validate numerical values before converting them into smaller data types.
Second is the software testing engineers should perform testing to identify the problem involving unexpected or unusually large value.
Third is the Version and Code review they need review changes and carefully validate reused software before the deployment.
Fourth failure handling software should have approriate exception handling to prevent error from causing a complete system failure. 