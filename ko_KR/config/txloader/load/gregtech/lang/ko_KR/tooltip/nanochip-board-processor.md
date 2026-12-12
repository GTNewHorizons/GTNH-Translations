#include:gregtech:nanochip-module
기판 {yellow:CCs}를 {aqua:'침전 냉각액'}로 세척하여 처리합니다.
{hr}
매초 제공된 {aqua:'침전 냉각액'}를 내부 탱크에 채우려고 합니다.
내부 탱크의 용량은 {dark_aqua:{var:capacity}{L}}이며, 기계가 작동하려면 탱크가 최소 절반 이상 채워져 있어야 합니다.
레시피를 실행하면 유체의 불순도가 점차 증가하며, 유체 양이 많을수록 불순해지는 데 더 오래 걸립니다.
GUI에서 배출 임계값을 설정하면 처리를 위해 유체를 자동으로 배출합니다. 기본값은 {aqua:{var:flush}%}입니다.
나노칩 레드스톤 입력 해치에 레드스톤 신호를 공급하면 유체 탱크가 자동으로 비워집니다.
수동 및 자동 배출에는 출력 해치가 필요합니다.
{hr}
불순도 비율 {aqua:(y%)}은 모듈의 효율에 영향을 줍니다.
{aqua:0%-{var:low}%} - {green:작동 시간 모디파이어 = {var:low_base}% + ({var:low_slope} * y%)}
{aqua:{var:low}%-{var:high}%} - 기본 동작
{aqua:{var:high}%-100%} - {dark_red:작동 시간 모디파이어 = 100% + (2% * y%)}
{hr}
{light_purple:{italic:흠뻑 적셔야 합니다}}