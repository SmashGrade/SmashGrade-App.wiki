https://github.com/microsoft/Federal-App-Innovation-Community/tree/main/topics/modern-auth/React-MSAL-AAD

```PowerShell
# Define the user and application (replace with your values)

Install-Module AzureAD
```

```PowerShell
Connect-AzureAD
```

```PowerShell
# wanja.bachmann_hftm.ch#EXT#@wbachmann.onmicrosoft.com -> DEV | wanja.bachmann@hftm.ch -> Prod
$mail = "wanja.bachmann_hftm.ch#EXT#@wbachmann.onmicrosoft.com" 

# Define available roles
$availableRoles = @("Dozent", "Kursadministrator", "Fachbereichsleiter", "Student")

# Prompt the user to select a role using a GridView
$selectedRole = $availableRoles | Out-GridView -Title "Select a Role" -PassThru

# Check if the user made a selection
if ($selectedRole) {
    Write-Host "Selected Role: $selectedRole"
    $app_role_name = $selectedRole
} else {
    Write-Host "No role selected. Defaulting to: $app_role_name"
}


$user = Get-AzureADUser -ObjectId $mail
$userdisplayname = (Get-AzureADUser -ObjectId $mail).displayname
# "transfer2023-smashgrade" -> Prod | "SmashGrade" -> DEV
$app_name = "SmashGrade" 
$appRegistrationObjectId = (Get-AzureADApplication -Filter "DisplayName eq 'transfer2023-smashgrade'").ObjectId


# Roles
# $user = Get-AzureADUser -ObjectId "$username"
$sp = Get-AzureADServicePrincipal -Filter "displayName eq '$app_name'"
$appRole = $sp.AppRoles | Where-Object { $_.DisplayName -eq $app_role_name }

# Get the App Role assignments for the user
$rmAppRoleAssignments = 
Get-AzureADUserAppRoleAssignment -ObjectId $user.ObjectId |`
    Where-Object { ($_.ResourceDisplayName -eq $app_name) -and ($_.PrincipalDisplayName -eq $userdisplayname) }

# Remove all direct assignments
foreach ($assignment in $rmAppRoleAssignments) {
    Remove-AzureADUserAppRoleAssignment -ObjectId $user.objectId -AppRoleAssignmentId $assignment.objectId
}

# Assign the user to the app role
New-AzureADUserAppRoleAssignment -ObjectId $user.ObjectId -PrincipalId $user.ObjectId -ResourceId $sp.ObjectId -Id $appRole.Id

# Get the App Role assignments for the user
$appRoleAssignments = 
Get-AzureADUserAppRoleAssignment -ObjectId $user.ObjectId |`
    Where-Object { $_.ResourceDisplayName -eq $app_name }

# Create a dictionary to map App Role Id to Description
$roleDescriptions = @{}
$sp.AppRoles | ForEach-Object { 
    $roleDescriptions[$_.Id] = $_.Description 
}

# Initialize an array to store the results
$results = @()

# Loop through each App Role assignment
foreach ($assignment in $appRoleAssignments) {
    $roleDescription = $roleDescriptions[$assignment.Id]
    
    # Create a custom object with the App Role Description
    $result = [PSCustomObject]@{
        "RoleDescription"      = $roleDescription
        "PrincipalDisplayName" = $assignment.PrincipalDisplayName
        "PrincipalType"        = $assignment.PrincipalType
        "ResourceDisplayName"  = $assignment.ResourceDisplayName
        "CreationTimestamp"    = $assignment.CreationTimestamp
    }
    # Add the result to the array
    $results += $result
}

# Display the results
$results | Format-Table -AutoSize
```