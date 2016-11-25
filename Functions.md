All global functions currently available in Gibbon v13:

```
__($text, $arg2 = null, $arg3 = null)

addressFormat($address, $addressDistrict, $addressCountry)

archiveNotification($connection2, $guid, $gibbonPersonID, $actionLink)

checkModuleReady($address, $connection2)

countLikesByContext($connection2, $moduleName, $contextKeyName, $contextKeyValue)

countLikesByContextAndGiver($connection2, $moduleName, $contextKeyName, $contextKeyValue, $gibbonPersonIDGiver, $gibbonPersonIDRecipient = null)

countLikesByContextAndRecipient($connection2, $moduleName, $contextKeyName, $contextKeyValue, $gibbonPersonIDRecipient)

countLikesByRecipient($connection2, $gibbonPersonIDRecipient, $mode = 'count', $gibbonSchoolYearID)

dateConvert($guid, $date)

dateConvertBack($guid, $date)

dateConvertToTimestamp($date)

dateConvertToTimestampGM($date)

daysUntilNextBirthday($birthday)

deleteLike($connection2, $moduleName, $contextKeyName, $contextKeyValue, $gibbonPersonIDGiver, $gibbonPersonIDRecipient, $title)

doesPasswordMatchPolicy($connection2, $passwordNew)

dump($object, $stop = false, $full = false)

emailBodyConvert($body)

formatName($title, $preferredName, $surname, $roleCategory, $reverse = false, $informal = false)

formatPhone($num)

getActionName($address)

getAge($guid, $stamp, $short = false, $yearsOnly = false)

getAlert($guid, $connection2, $gibbonAlertLevelID)

getAlertBar($guid, $connection2, $gibbonPersonID, $privacy = '', $divExtras = '', $div = true, $large = false)

getEditor($guid, $tinymceInit = true, $id, $value = '', $rows = 10, $showMedia = false, $required = false, $initiallyHidden = false, $allowUpload = true, $initialFilter = '', $resourceAlphaSort = false)

getFastFinder($connection2, $guid)

getGibbonMailer($guid)

getHighestGroupedAction($guid, $address, $connection2)

getHighestMedicalRisk($guid, $gibbonPersonID, $connection2)

getLastYearGroupID($connection2)

getLog($connection2, $gibbonSchoolYearID, $gibbonModuleID = null, $gibbonPersonID = null, $title = null, $startDate = null, $endDate = null, $ip = null, $array = null)

getLogByID($connection2, $gibbonLogID)

getMaxUpload($guid, $multiple = '')

getMinorLinks($connection2, $guid, $cacheLoad)

getModuleCategory($address, $connection2)

getModuleEntry($address, $connection2, $guid)

getModuleID($connection2, $address)

getModuleIDFromName($connection2, $name)

getModuleName($address)

getNextSchoolYearID($gibbonSchoolYearID, $connection2)

getNextYearGroupID($gibbonYearGroupID, $connection2)

getParentDashboardContents($connection2, $guid, $gibbonPersonID)

getParentPhotoUploader($connection2, $guid)

getPasswordPolicy($guid, $connection2)

getPreviousSchoolYearID($gibbonSchoolYearID, $connection2)

getRoleCategory($gibbonRoleID, $connection2)

getRoleList($gibbonRoleIDAll, $connection2)

getRollGroupTable($guid, $gibbonRollGroupID, $columns, $connection2, $confidential = true, $orderBy = 'Normal')

getSalt()

getSettingByScope($connection2, $scope, $name)

getSmartWorkflowHelp($connection2, $guid, $step = '')

getStaffDashboardContents($connection2, $guid, $gibbonPersonID)

getStudentDashboardContents($connection2, $guid, $gibbonPersonID)

getSystemSettings($guid, $connection2)

getTerms($connection2, $gibbonSchoolYearID, $short = false)

getUnit($connection2, $gibbonUnitID, $gibbonHookID, $gibbonCourseClassID)

getUserPhoto($guid, $path, $size)

getWeekNumber($date, $connection2, $guid)

getYearGroups($connection2)

getYearGroupsFromIDList($guid, $connection2, $ids, $vertical = false, $translated = true)

htmlPrep($str)

is_leap_year($year)

isActionAccessible($guid, $connection2, $address, $sub = '')

isGuid($text)

isModuleAccessible($guid, $connection2, $address = '')

isSchoolOpen($guid, $date, $connection2, $allYears = '')

msort($array, $id = 'id', $sort_ascending = true)

nl2brr($string)

printClassGroupTable($guid, $gibbonCourseClassID, $columns, $connection2)

printPagination($guid, $total, $page, $pagination, $position, $get = '')

printUserPhoto($guid, $path, $size)

randomPassword($length)

renderGradeScaleSelect($connection2, $guid, $gibbonScaleID, $fieldName, $valueMode, $honourDefault = true, $width = 50, $selectedMode = 'value', $selectedValue = null)

returnProcess($guid, $return, $editLink = null, $customReturns = null)

setCurrentSchoolYear($guid,  $connection2)

seti18n($connection2, $guid, $i18ncode)

setLanguageSession($guid, $row)

setLike($connection2, $moduleName, $gibbonSchoolYearID, $contextKeyName, $contextKeyValue, $gibbonPersonIDGiver, $gibbonPersonIDRecipient, $title, $comment = null)

setLog($connection2, $gibbonSchoolYearID, $gibbonModuleID, $gibbonPersonID, $title, $array = null, $ip = null)

setNotification($connection2, $guid, $gibbonPersonID, $text, $moduleName, $actionLink)

setStringReplacementList($connection2, $guid)

sidebar($gibbon, $pdo)

tinymceStyleStripTags($string, $connection2)

ynExpander($guid, $yn, $translation = true)
```