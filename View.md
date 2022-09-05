# Bottom Navigation Bar Setup
1. Create a `bottom_nav_menu.xml` file an `<item>` for each tab bar.
```
<menu xmlns:android="http://schemas.android.com/apk/res/android">
    <item android:title="Home"
        android:icon="@drawable/ic_baseline_home_24"
        android:id="@+id/homeNavItem"/>
</menu>
```

2. Place a `bottomNavigationView` at the bottom of an activity with a frame layout that will hold a fragment.

3.  Add a `setOnItemSelectedListener` to the `bottomNavigationView` that will replace the fragment in the frame layout when an item is selected.
```
binding.bottomNavigationView.setOnItemSelectedListener {
            when(it.itemId) {
                R.id.homeNavItem -> {
                    replaceFragment(HomeFragment())
                    return@setOnItemSelectedListener true
                }

                R.id.profileNavItem -> {
                    replaceFragment(ProfileFragment())
                    return@setOnItemSelectedListener true
                }

                R.id.settingsNavItem -> {
                    replaceFragment(SettingsFragment())
                    return@setOnItemSelectedListener true
                }
                else -> {
                    return@setOnItemSelectedListener true
                }
            }
        }
    }

    private fun replaceFragment(fragment: Fragment) {
        val fragmentManager = supportFragmentManager
        val transaction = fragmentManager.beginTransaction()
        transaction.replace(R.id.frame_layout, fragment)
        transaction.commit()
    }
```
