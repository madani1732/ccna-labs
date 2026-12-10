\# Day 04 - Commands



\## Command Reference



\### 1. Accessing CLI modes

```

enable

en

configure terminal

conf t

exit

```



\### 2. Setting the enable password

```

enable password CCNA

```



\### 3. Displaying the configuration

```

show running-config

show startup-config

do show running-config

do show startup-config

```



\### 4. Saving the configuration

```

write

write memory

copy running-config startup-config

```



\### 5. Encrypting passwords

```

service password-encryption

```



\### 6. Setting the enable secret

```

enable secret Cisco

```



\### 7. Disabling password encryption

```

no service password-encryption

```



\### 8. Removing the enable password

```

no enable password

```



\## Lab (R1)



\### Task 1 - Hostname

```

Router(config)# hostname R1

```



\### Task 2 - Enable password CCNA

```

R1(config)# enable password CCNA

```



\### Task 3 - Exit to user EXEC and test

```

(write the commands I used)

```



\### Task 4 - View the password in running-config

```

R1# show running-config

```



\### Task 5 - Encrypt passwords

```

R1(config)# service password-encryption

```



\### Task 6 - View the password in running-config

```

R1# show running-config

```



\### Task 7 - Enable secret Cisco

```

R1(config)# enable secret Cisco

```



\### Task 8 - Exit and return to privileged EXEC

Which password did I use? \*\*enable secret Cisco\*\*



\### Task 9 - View the passwords

\- Type number of enable password: (write from my output)

\- Type number of enable secret: (write from my output)



\### Task 10 - Save

```

R1# write

```

or

```

R1# write memory

```

or

```

R1# copy running-config startup-config

```

