Welcome to the Python-Interview-questions wiki!


Q-1 Write a python program which finds the word india from a given paragraph .

Below is the paragraph:
++++++++

His parents lived in Ghumusar Nuagam, Bellaguntha, Ganjam district, around 80 km from Bramhapur.[1] He was educated at Ravenshaw College in Odisha but, due to his interest in aviation, dropped out and trained as a pilot. Patnaik flew with private airlines but at the start of the Second World War he joined the Royal Indian Air Force. He eventually became the head of air transport command. While in service, he developed an interest in nationalist politics and used air force transports to deliver what was seen as subversive literature to Indian troops. He was jailed by the British for dropping political leaflets to Indian soldiers fighting under British command in Burma and flying clandestine missions that carried Congress Party leaders from hideouts across India to secret meetings that charted the independence struggle. However Patnaik remained committed to fighting the Axis Powers.
++++++++
Answer-->

paragraph = """
His parents lived in Ghumusar Nuagam, Bellaguntha, Ganjam district, around 80 km from Bramhapur.[1] 
He was educated at Ravenshaw College in Odisha but, due to his interest in aviation, dropped out and trained as a pilot. 
Patnaik flew with private airlines but at the start of the Second World War he joined the Royal Indian Air Force. 
He eventually became the head of air transport command. While in service, he developed an interest in nationalist politics 
and used air force transports to deliver what was seen as subversive literature to Indian troops. He was jailed by the British 
for dropping political leaflets to Indian soldiers fighting under British command in Burma and flying clandestine missions that 
carried Congress Party leaders from hideouts across India to secret meetings that charted the independence struggle. 
However, Patnaik remained committed to fighting the Axis Powers.
"""

# Convert the paragraph to lowercase for case-insensitive matching
lowercase_paragraph = paragraph.lower()

# Identify occurrences of the word "india"
occurrences = lowercase_paragraph.count("india")

print(f'The word "India" appears {occurrences} times in the paragraph.')

