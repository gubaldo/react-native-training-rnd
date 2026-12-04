# M04 Write-Up — Core Components, Layout and Navigation

> Fill this in as you go. Write it so a trainee starting this stage next cohort could follow your
> path on their own.

## What I built

The Profile, Edit Profile and Settings screens, navigation between them, and the accessibility
checklist.

## Why it's built this way (key decisions)

- In RootNavigator, Tabs is inside the root Stack.Navigator with Profile and Settings as bottom tabs, while EditProfile is a screen on the root stack. Placing EditProfile on the root stack hides the bottom tab bar during editing and provides native stack transitions and back navigation, while keeping Profile and Settings one tap away in the tab bar.
- In EditProfileScreen, onSave runs validateProfile(values) and checks isValid(nextErrors) before calling updateProfile with trimmed name, email, and phone values; editing a field in change(field, value) clears that field's error (errors[field]: undefined). I'm confident in the rules by testing boundary cases—empty or whitespace-only values, invalid formats, and save failures (saveError)—and verifying that error messages and save states behaved as expected.
- Clear Screen Reader Labels & Roles (accessibilityLabel, accessibilityRole and accessibilityHint)

## How to build it (teach it to the next trainee)

1. Nest Tabs (Profile and Settings) inside a root Stack.Navigator with EditProfile, applying colors from useTheme() to screenOptions.
2. Wrap the Screen in Safe Area & Keyboard Containers.
3. Build Accessible Form Fields & Clear Errors.

## Concepts worth explaining

Phones have different screen shapes, top cutouts, and bottom gesture bars, which can block buttons or text if layout spacing is fixed that's why react-native-safe-area-context is important so we can read the inset values across iOS and Android devices.

## What tripped me up

None

## Checkpoint evidence

Go to evidence/m04 to see the screenshot and md files.

## What I'd do differently

None
