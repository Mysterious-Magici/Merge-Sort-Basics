
   def mergeSort(self, nums):
        if len(nums) <= 1:
            return nums
        mid = len(nums) // 2
        left_half = nums[:mid]
        right_half = nums[mid:]
        # The recursive calls need to use 'self' because they are methods of the class
        left_sorted = self.mergeSort(left_half)
        right_sorted = self.mergeSort(right_half)
        return self.merge(left_sorted, right_sorted)

  def merge(self, left, right):
        sorted_list = []
        i = j = 0
       # Corrected condition: compare indices with lengths of lists
        while i < len(left) and j < len(right):
            if left[i] < right[j]:
                sorted_list.append(left[i])
                i += 1
            else:
                sorted_list.append(right[j])
                j += 1
        # Append any remaining elements from the left or right list
        sorted_list.extend(left[i:])
        sorted_list.extend(right[j:])
        return sorted_list
