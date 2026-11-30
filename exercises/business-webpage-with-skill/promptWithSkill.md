# Below is the prompt to use with skill.
## Prompt arranged as :
    - Context
    - Instructions
    - Input
    - Output
### Pre-Requisite:
 - Install the frontend-design skill from Claude Code.
 - Command : "npx skills add https://github.com/anthropics/skills --skill frontend-design"

Context : I am a business owner of a pet grooming salon. Wanted to build a customer facing website that can allow them to search and book the services offered by the business.

Instructions:
- Use the frontend-design skill to build this website. 
- A hero section with the business name  and tagline
- An interactive booking quiz: Pet type (Dog/Cat/Other) → Size (Small/Medium/Large) → Service (Bath & Brush, Full Groom, Spa Day) → shows a price estimate
- A services section with 4 services, each with a description and price
- A gallery section with image placeholders of happy pets
- For pictures use only native indian breeds and source can be any like instagram, facebook,etc.
- A booking form with pet name, owner name, phone, and preferred date
- The site should be accessible both on mobile and laptop.
- Theme of the webpage can be any pastel shade.

Input:
- Business Name = "Mindful Paws"
- Tagline = "Where grooming meets calm"
- file Name = "MindfulPaws_Landing_WithSkill_v1.html"

Output:
- single html file for the end consumer with the specified file name.

Other Instructions:
- Please note down the time taken to process the whole prompt, tokens used and the date and time of the day it is being executed and save it in sessionDetails.txt file.
- If the file is prefilled with some earlier execution, Please append the new details and add a separator line between the sections.

Format for sessionDetails.txt file:

#################
Date : <prompt run date>
Prompt Start Time :
Prompt End Time:
Tokens used :
##################