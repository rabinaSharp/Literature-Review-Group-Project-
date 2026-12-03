# Literature Review: Cybersecurity in IoT-Based Smart Healthcare Systems

## Research Question

How can cybersecurity be used to protect IoT-based smart healthcare systems
from cyber threats and protect the privacy and security of patient data?

## Introduction

The Internet of Things (IoT) is increasingly used in smart healthcare through
wearable devices, remote patient-monitoring systems, smart medical equipment,
mobile health applications, and cloud-based healthcare platforms. These
technologies help healthcare providers monitor patients, collect health data,
support diagnosis, and deliver remote care.

However, IoT healthcare systems collect, transmit, and store sensitive patient
information. If these systems are not properly secured, cybercriminals may
steal, change, or misuse patient data. Cyberattacks can also interrupt
healthcare services and create risks for patient safety.

Cybersecurity is therefore essential in smart healthcare. It protects the
confidentiality, integrity, and availability of patient information and IoT
medical devices. This literature review examines the main cybersecurity
threats in IoT-based smart healthcare systems and evaluates security measures
such as authentication, encryption, access control, blockchain, and
artificial intelligence-based intrusion detection.

## Literature Review Matrix





## Literature Review

### IoT in smart healthcare

IoT technology is used in smart healthcare to connect medical devices, sensors,
patients, healthcare professionals, and healthcare information systems. Common
examples include wearable fitness trackers, remote heart-rate monitors,
smartwatches, glucose monitors, smart hospital beds, and connected medical
equipment.

These devices can send patient data to doctors, nurses, hospitals, or cloud
platforms in real time. IoT healthcare can improve patient monitoring, support
early diagnosis, reduce hospital visits, and improve healthcare efficiency.
However, because these systems handle sensitive health information, they need
strong cybersecurity protection. [33][43][45]

### Cybersecurity threats in IoT healthcare

IoT-based healthcare systems face several cybersecurity threats. These include
unauthorised access, data breaches, malware, ransomware, device tampering,
replay attacks, man-in-the-middle attacks, denial-of-service attacks, and
insider threats.

Cybercriminals may try to access patient records, change medical data, take
control of medical devices, or interrupt healthcare services. These threats
can affect patient privacy, data accuracy, and patient safety. Therefore,
smart healthcare systems must protect not only data but also connected medical
devices and communication networks. [31][33][34]

### Authentication and access control

Authentication is one of the most important cybersecurity measures in IoT
healthcare. It ensures that only authorised users and devices can access the
healthcare system. Access control limits what each user or device can do,
reducing the risk of misuse or unauthorised access to patient records.

Common authentication methods include passwords, multi-factor authentication,
biometric authentication, digital certificates, and role-based access control.
However, many IoT medical devices have limited memory, processing power, and
battery capacity. Therefore, authentication methods must be strong but also
lightweight and efficient. [33][43][50]

### Encryption and secure communication

Encryption protects patient data while it is stored, transmitted, or processed.
It converts readable data into a secure format so that unauthorised users
cannot easily understand it. Encryption is important because patient data may
move between IoT devices, gateways, hospitals, cloud platforms, and healthcare
professionals.

Secure communication also helps protect data integrity. This means that health
information cannot be changed or tampered with during transmission. Secure
network design, firewalls, secure gateways, and intrusion detection systems
can further protect communication between IoT healthcare devices and healthcare
systems. [33][43]

### Blockchain for secure data sharing

Blockchain can improve data security and privacy in IoT healthcare through
decentralisation, immutability, transparency, and secure access control.
Instead of storing all patient data in one central system, blockchain can
distribute data across a network, reducing the risk of a single point of
failure.

Blockchain can support secure sharing of electronic health records and remote
health-monitoring data. It can also help ensure that medical records have not
been changed. However, blockchain may not be suitable for every IoT healthcare
device because it can require significant computing power, storage, and energy. [49][53]

### Artificial intelligence for cybersecurity

Machine learning and deep learning can improve cybersecurity by detecting
unusual behaviour, cyberattacks, and security anomalies in IoT healthcare
networks. AI-based intrusion detection systems can identify threats that
traditional security tools may miss, including new or changing attacks.

For example, an intrusion detection system can detect unusual data traffic,
unauthorised access attempts, or abnormal behaviour from a medical device.
This can help healthcare providers respond quickly before an attack causes
serious harm. However, AI-based systems need good-quality datasets and must
be tested in real healthcare environments. [31][54][58]

### Human and organisational cybersecurity

Cybersecurity in smart healthcare is not only about technology. Healthcare
staff training, security policies, organisational procedures, and user
awareness also affect the security of healthcare systems.

Healthcare workers must understand how to create strong passwords, recognise
phishing emails, avoid unsafe links, and report suspicious activity.
Hospitals and healthcare organisations should also have clear cybersecurity
policies, regular system updates, backup plans, and incident-response
procedures. [34]

## Common Themes

1. **Security and privacy threats in IoT healthcare**  
   IoT healthcare systems face threats including unauthorised access, data
   breaches, malware, device tampering, replay attacks, man-in-the-middle
   attacks, and denial-of-service attacks.

2. **Authentication and access control**  
   Strong authentication and access control prevent unauthorised users and
   devices from accessing healthcare systems and patient records.

3. **Data encryption and secure communication**  
   Encryption protects patient data during storage and transmission, while
   secure communication protects data integrity across IoT devices and
   healthcare systems.

4. **Blockchain for privacy and data integrity**  
   Blockchain can improve secure data sharing, data integrity, transparency,
   and access control in IoT healthcare systems.

5. **AI-based intrusion detection**  
   Machine learning and deep learning can detect abnormal behaviour,
   cyberattacks, and security threats in IoT healthcare networks.

6. **Human and organisational factors**  
   Cybersecurity also depends on staff awareness, training, security policies,
   and organisational procedures.

## Research Gaps and Unresolved Issues

- Many IoT healthcare devices have limited memory, processing power, and
  battery capacity, making it difficult to apply strong security controls.
- There is a lack of consistent international security standards for IoMT
  devices and smart healthcare systems.
- More research is needed on lightweight encryption and authentication methods
  for resource-constrained medical devices.
- Few studies test AI-based intrusion detection systems in real hospital or
  clinical environments.
- Blockchain-based solutions may improve security, but their scalability,
  cost, energy use, and suitability for small IoT devices require further
  research.
- More research is needed on secure data sharing between hospitals, cloud
  providers, patients, and third-party healthcare applications.
- Patient privacy, informed consent, and regulatory compliance remain major
  challenges in smart healthcare systems.
- Healthcare staff awareness and cybersecurity training require further
  investigation. [33][34][43][53]

## Literature Map

```text
                         IoT-Based Smart Healthcare Systems
                                        |
        -------------------------------------------------
        |                       |                       |
  IoT medical devices     Communication networks     Cloud / healthcare systems
        |                       |                       |
  Wearables, sensors,     Data transmission,        Electronic health records,
  remote monitoring       gateways, cloud links     patient information
        |                       |                       |
        ------------------------|-----------------------
                                        |
                            Cybersecurity threats
                                        |
        -------------------------------------------------
        |                       |                       |
  Unauthorised access     Data breaches / tampering   Denial-of-service attacks
        |                       |                       |
        ------------------------|-----------------------
                                        |
                          Cybersecurity countermeasures
                                        |
        -------------------------------------------------
        |               |               |               |
  Authentication   Encryption      Access control   AI-based intrusion detection
        |               |               |               |
        ------------------------|-----------------------
                                        |
                        Secure and privacy-preserving
                            smart healthcare
                                        |
                                  Research gap:
              Lightweight, scalable, and practical cybersecurity
              solutions for resource-constrained IoMT devices
```

## Conclusion

IoT technology improves smart healthcare by enabling real-time monitoring,
remote care, and data-driven decision-making. However, connected medical
devices and sensitive patient data create serious cybersecurity risks.

The literature shows that cybersecurity can protect IoT-based smart healthcare
systems through authentication, encryption, access control, secure
communication, blockchain, and AI-based intrusion detection. Future research
should focus on lightweight, affordable, scalable, and practical security
solutions for resource-constrained IoT healthcare devices.

## References

A

Neto, E. C. P., Dadkhah, S., Molyneaux, H., et al. (2024). A review of machine
learning-based IoT security in healthcare: A dataset perspective. *Computer
Communications*.

Raj, A., & Prakash, S. (2024). Privacy preservation of the Internet of Medical
Things using blockchain. *Health Services and Outcomes Research Methodology,
24*, 112–139. https://doi.org/10.1007/s10742-023-00306-1

Si-Ahmed, A., Al-Garadi, M. A., & Boustia, N. (2023). Survey of machine
learning based intrusion detection methods for Internet of Medical Things.
*Applied Soft Computing, 140*, 110227.
https://doi.org/10.1016/j.asoc.2023.110227

Suleski, T., Ahmed, M., Yang, W., & Wang, E. (2023). A review of multi-factor
authentication in the Internet of Healthcare Things. *Digital Health*.
https://doi.org/10.1177/20552076231177144

Upadrista, V., Nazir, S., & Tianfield, H. (2023). Secure data sharing with
blockchain for remote health monitoring applications: A review. *Health and
Technology, 13*, 419–439. https://doi.org/10.1007/s40860-023-00204-w

Vulnerability to cyberattacks and sociotechnical solutions for health care
systems: Systematic review. (2024). *Journal of Medical Internet Research,
26*, e46904. https://www.jmir.org/2024/1/e46904/

Wani, R. U. Z., Thabit, F., & Can, O. (2024). Security and privacy challenges,
issues, and enhancing techniques for Internet of Medical Things: A systematic
review. *Security and Privacy, 7*(5), e409.
https://doi.org/10.1002/spy2.409
